---
applyTo: "**"
---

Generate a full backlog (features, epics, stories with acceptance criteria and business value) from workshop discussion content, diff against live data, preserve manual edits, and seed to DynamoDB.

---

## Execution Strategy

This command processes large volumes of discussion content. To avoid context limits and enable iterative refinement:

- **Phase 2**: Use parallel Task agents (one per day/bucket) to read and classify discussions concurrently. Each agent reads all summary and implications files for its day and returns structured context entries.
- **Phase 2.5**: Load `system-catalog.json` and the Integration Gravity Index from `cross-domain-systems.md`, resolve each discussion's `systemsMentioned` references, filter noisy systems and Satellite/Keep Manual systems, classify the rest into gravity tiers and integration complexity tiers, and extract per-system integration interfaces. This enriches the context map with gravity-scored integration profiles that drive story decomposition depth and estimation in Phase 3.
- **Phase 3**: Generate each feature as a **separate partial file** under `api/xd-backlog/data/backlog-seeds/partials/{workshopId}/`. Use parallel Task agents (up to 4 at a time) with the full discussion context (including integration profiles) embedded in each agent's prompt. Assemble partials into the final seed file after all features are generated.
- **Cross-referencing**: Bake cross-session references into the initial generation prompts for each feature rather than running separate refinement passes. Each feature agent receives context from ALL relevant session types, not just its primary source.

### Partial File Structure

```
api/xd-backlog/data/backlog-seeds/
  {workshopId}.json                          # Assembled final seed
  partials/{workshopId}/
    feature-1-{slug}.json                    # Individual feature objects
    feature-2-{slug}.json
    ...
```

Each partial contains a single feature object (NOT wrapped in a `features` array). The assembly step combines them:

```javascript
const seed = { workshopId, features: [partial1, partial2, ...] };
```

---

## Phase 1: Resolve Workshop

The user will provide a workshop name (e.g., "February Bankruptcy Workshop").

1. Read `docs/xd-playground/workshops/prototype/src/data/workshops.json`
2. Match the input against workshop `name` fields (case-insensitive, partial match OK)
3. If no match or ambiguous, list all available workshops and ask the user to pick
4. Extract and confirm with the user:
   - `workshopId` (e.g., `feb-2026-bankruptcy`)
   - `domain` (e.g., `Bankruptcy`)
   - Number of discussions across all buckets
   - Breakdown by session type (see Phase 2)

Wait for user confirmation before proceeding.

---

## Phase 2: Read and Classify Discussion Content

**Use parallel Task agents** - one per bucket/day - to read discussions concurrently. Each agent reads all summary and implications files for its bucket and returns structured context.

For each discussion in the resolved workshop's `buckets[].discussions[]`:

1. Read the **Summary** markdown from `docs/discussions/{sourcePath}/{summaryFile}`
   - If not found, try `docs/discussions/{domain}/odr/{restOfSourcePath}/{summaryFile}` as fallback
2. Read the **Implications** markdown from `docs/discussions/{sourcePath}/{implicationsFile}` (if `implicationsFile` exists)
   - Same fallback pattern
3. **Classify** each discussion into a session category based on its `sessionType` field:

| Category | Matching `sessionType` values | What to look for |
|---|---|---|
| **Prototype** | `Prototype Demo`, `Prototype Review` | UI workflows, user feedback, requirements gaps, design decisions |
| **Observation (ODR)** | `Observation`, `Continuation Observation` | Current process details, pain points, new process requirements, user roles, workflow steps - **primary source for frontend stories** |
| **Tech** | `Technical Deep Dive`, `Technical` | System architecture, data models, integrations, APIs, constraints - **primary source for backend stories** |
| **General** | `Internal Kickoff`, `Workshop`, `Remote Workshop`, `Readout`, or anything else | Context, goals, scope, cross-cutting concerns |

4. Build a context map keyed by `discussionId`:

```
discussionId -> {
  title,
  sessionType,
  category: 'prototype' | 'odr' | 'tech' | 'general',
  bucketId,
  bucketLabel,
  keyTopics[],
  summaryContent (full markdown),
  implicationsContent (full markdown or null),
  integrations: [
    {
      systemId: "ndc",
      systemName: "NDC (National Data Center)",
      tier: 1 | 2 | 3,
      integrationMethod: "API" | "SFTP" | "EDI" | ...,
      <PRODUCT_SLUG>Strategy: "Replicate Adapter" | "Integrate" | ...,
      context: "from systemsMentioned[].context",
      gravityScore: 13,
      gravityTier: "critical-mass" | "high-orbit" | "low-orbit" | "satellite",
      integrationInterfaces: ["SFTP (NACHA/BAI)", "Lockbox table"]
    }
  ]
}
```

The `integrations` array is populated in Phase 2.5 by resolving each discussion's `systemsMentioned[].systemId` against the system catalog. Noisy systems are excluded; only integration-relevant systems appear here.

If any discussion files are missing, note them and proceed with available content. Do NOT skip discussions that have at least a title and keyTopics in `workshops.json`.

---

## Phase 2.5: Build Integration Context from System Catalog

After reading discussions, resolve each discussion's system references against the catalog to build integration profiles that inform complexity estimation in Phase 3.

1. Read `docs/xd-playground/workshops/prototype/src/data/system-catalog.json`
2. Read `docs/discussions/Tech-Readout/cross-domain-systems.md` and extract the **Integration Gravity Index** - the four-dimension scoring (Orbit, Signal, Mass, Drag) and composite Gravity Score for each system
3. For each discussion's `systemsMentioned[]` array (from `workshops.json`), look up the `systemId` in both the catalog and the gravity index
4. Apply the **noise filter** to discard systems irrelevant to implementation complexity
5. Classify surviving systems into **integration complexity tiers** and assign **gravity tiers**
6. For each surviving system, extract the list of **distinct integration interfaces** documented in `cross-domain-systems.md` (e.g., SAP has BAPIs, SOAP web services, CTRHIST staging table, nightly BCS job, lockbox file processing)
7. Attach the filtered, tiered, gravity-scored integration list to each discussion's context map entry (the `integrations` array defined in Phase 2)

### Noise Filter

Exclude systems matching ANY of these criteria from complexity analysis. These represent manual-only tools, pure regulatory rule sets, retired feeds, or historical artifacts that do not drive implementation work:

| Filter Rule | Matched Systems |
|---|---|
| `integrationMethod: "N/A"` | teams, confluence, cfpb, fema, nfip, protelesis |
| `integrationMethod: "Manual"` AND `<PRODUCT_SLUG>Strategy: "Keep Manual"` | google-earth, realtor-com, redfin, netr-online, county-recorders, mls, fax, nitro-pdf, adobe-acrobat, meridian, dmm-portal, xactimate, marsh, seattle-specialty, thirteen-network, venminder, us-bank, fannie-mae |
| `<PRODUCT_SLUG>Strategy: "N/A"` | verapro-nationstar (historical only) |
| `<PRODUCT_SLUG>Strategy: "Retire"` with no active integration role | cosi |

**Borderline systems**: Systems with `integrationMethod: "Manual"` but `<PRODUCT_SLUG>Strategy` of `"Replace"` or `"Integrate"` represent manual workflows being automated (e.g., bron, mclarens, friedman-bartolo). Include these but tag them as **workflow automation** rather than **integration complexity** - they affect scope but do not trigger the tier-based point adjustments below.

**Satellite / Keep Manual exclusion**: Systems in the gravity index's Satellite tier (score ≤ 6) with strategy `"Keep Manual"` represent business rules or manual-only workflows with no system-to-system integration. These systems (NCHFA, Fannie Mae, PACER, FHA, USDA, Venminder) MUST NOT generate dedicated integration stories. They may appear as contextual references in other stories (e.g., "NCHFA loans are blocked from IVR pay-by-phone") but never as a `systemIntegrations` entry that drives story creation.

### Gravity Tiers (Story Decomposition Depth)

The Integration Gravity Index from `cross-domain-systems.md` scores systems across four dimensions (Orbit, Signal, Mass, Drag, each 1-5) to produce a composite Gravity Score. This score determines how deeply the backlog decomposes integration work into separate stories:

| Gravity Tier | Score Range | Story Decomposition Depth | Example Systems |
|---|---|---|---|
| **Critical Mass** | 15-20 | Dedicated story per distinct integration interface; bidirectional flows require separate inbound and outbound stories; data transformation and staging stories where Mass ≥ 4 | SAP (20), ILS (19), AMS (18), SQL Server (18), Bank of Texas (15), First Allegiance (15) |
| **High Orbit** | 10-14 | Dedicated stories for primary interfaces; single story can cover a unidirectional flow, but multi-protocol systems (Signal ≥ 3) need per-protocol stories | Mitel IVR (14), NDC (13), PowerShell (13), Concur (12), Wells Fargo (12), Documentum (12), SharePoint (11), Primera (10) |
| **Low Orbit** | 7-9 | Standard integration stories; one story per system unless multiple distinct data flows exist | Auto Quotes (9), Parascript (9), S3 (8), LexisNexis (7), Federal Reserve (7) |
| **Satellite** | ≤ 6 | No integration stories; manual-only | NCHFA (6), Fannie Mae (5), PACER (4), FHA (4), USDA (4), Venminder (3) |

**Gravity dimension signals for story shaping:**

- **High Orbit score (4-5)**: System connects to many others - stories must account for upstream/downstream data dependencies and sequencing
- **High Signal score (4-5)**: Multiple integration protocols - each distinct protocol pattern warrants its own story (e.g., SAP's BAPIs vs. SOAP vs. CTRHIST staging)
- **High Mass score (4-5)**: Complex data volumes and formats - include data transformation, validation, and mapping stories; explicitly cover unmapped or ambiguous data (e.g., SAP's 41K unmapped GL rows)
- **High Drag score (4-5)**: Migration resistance and open questions - include migration parity stories, legacy behavior documentation ACs, and spike/investigation stories for unresolved questions

### Integration Complexity Tiers (Story Point Adjustment)

Classify non-noisy systems into tiers based on `integrationMethod`. These tiers drive story point adjustments in Phase 3.

| Tier | `integrationMethod` values | Story Point Adjustment | Example Systems |
|---|---|---|---|
| **Tier 3 (High)** | `SDK`, `Hybrid` with multiple patterns | +3-5 points | ivr (Mitel .NET SDK), sap (BAPIs + SOAP + staging), parascript (.NET OCR), first-american (portal + SFTP) |
| **Tier 2 (Moderate)** | `SFTP`, `EDI`, `API` | +2-3 points | bank-of-texas, ndc, fha, corelogic, lexisnexis, mers, ofac, bnc, sharepoint |
| **Tier 1 (Low)** | `Web Scraping`, `Database` (for replace targets) | +1-2 points | wall-street-journal, freddie-mac, federal-reserve |

**Multipliers applied during Phase 3 estimation:**

- Story touches **2+ Tier 2/3 systems**: add +2 story points on top of the highest single-system adjustment
- Epic contains **3+ integration-dependent stories**: bump the epic's `tShirtSize` up one level (XS->S, S->M, M->L, L->XL)
- System has `<PRODUCT_SLUG>Strategy: "Replicate Adapter"`: the story MUST include an AC validating adapter parity with the legacy system behavior

### Output

After this phase, every discussion context map entry has a populated `integrations` array (empty if all its `systemsMentioned` were filtered as noise). Pass the enriched context map to Phase 3 agents.

---

## Phase 3: Generate Initial Seed JSON (Per-Feature Partials)

Generate each feature as a **separate partial file** using parallel Task agents. Each agent receives:
- The full discussion context from Phase 2 relevant to its feature (including the `integrations` array from Phase 2.5)
- Cross-session context from other session types (e.g., Tech session context for ODR-sourced epics)
- The exact JSON schema and generation rules below

Generate **business features** first (derived from discussion themes), then **architecture features** (derived from integration profiles across all discussions). Architecture features represent foundational integration infrastructure that business features depend on - see "Architecture Feature Generation" under Generation Rules.

Write partials to `api/xd-backlog/data/backlog-seeds/partials/{workshopId}/feature-N-{slug}.json`.

### File Structure (assembled seed)

```json
{
  "workshopId": "{workshopId}",
  "features": [
    {
      "title": "...",
      "featureType": "business|architecture",
      "description": "...",
      "priority": "critical|high|medium|low",
      "tShirtSize": "XS|S|M|L|XL",
      "businessValue": "As a [role] I want [capability] so that [outcome]",
      "jiraKey": "<PROJECT_KEY>-123 (optional, preserved from live data)",
      "sourceDiscussionIds": ["d1-xxx", "d2-yyy"],
      "epics": [
        {
          "title": "...",
          "description": "...",
          "priority": "critical|high|medium|low",
          "tShirtSize": "XS|S|M|L|XL",
          "businessValue": "As a [role] I want [capability] so that [outcome]",
          "jiraKey": "<PROJECT_KEY>-124 (optional)",
          "sourceDiscussionIds": ["day-1/d1-xxx"],
          "stories": [
            {
              "title": "...",
              "description": "...",
              "priority": "critical|high|medium|low",
              "storyPoints": 1|2|3|5|8|13,
              "businessValue": "As a [role] I want [capability] so that [outcome]",
              "jiraKey": "<PROJECT_KEY>-125 (optional)",
              "sourceDiscussionIds": ["d1-xxx"],
              "systemIntegrations": ["ndc", "bank-of-texas"],
              "acceptanceCriteria": [
                {
                  "given": "...",
                  "when": "...",
                  "then": "...",
                  "sourceDiscussionId": "d1-xxx",
                  "sourceDiscussionComment": "Why this discussion is relevant to this AC."
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### Business Value Statements

Every feature, epic, and story MUST include a `businessValue` field using the format:

**"As a [role] I want [capability] so that [outcome]"**

Guidelines:
- **Role**: Use actual user roles observed in sessions (BK Maintenance Specialist, BK Asset Manager, BK Supervisor, Cashier, BK Support Staff, Account Officer, Tax Clerk, Escrow Analyst, Insurance Specialist, SNSC Attorney, Program Architect, etc.)
- **Capability**: Describe what the user wants to do, grounded in the discussion content
- **Outcome**: Focus on measurable business outcomes - time saved, errors eliminated, compliance risk reduced, accuracy improved. Reference specific pain points from the discussions where possible.
- Stories should reference the most specific role; epics can reference a broader role; features reference the primary beneficiary group
- Do NOT use generic roles like "user" or "system administrator" when a specific operational role was identified in the sessions

### Association Model

Items at different levels link to different scopes:

- **Features** `sourceDiscussionIds`: All discussions that inform this capability area. Business features (`featureType: "business"`) represent the workshop's high-level capability areas. Architecture features (`featureType: "architecture"`) reference the Tech sessions and integration-heavy discussions that drove infrastructure needs.
- **Epics** `sourceDiscussionIds`: Should use `{bucketId}/{discussionId}` format (e.g., `day-1/d1-prototype-demo`). Epics represent work groupings within a feature and should reference the specific bucket(s) where the work was discussed.
- **Stories** `sourceDiscussionIds`: The specific discussion(s) where this requirement originated or was detailed. A story can reference multiple discussions.

### Session-Type-Aware Generation

Use the session category to inform what kind of stories to extract:

- **From Prototype sessions**: User-facing workflow stories, UI requirements, design feedback, interaction patterns. These often surface as frontend stories around navigation, forms, and visual presentation.
- **From ODR sessions**: Process-level stories about how users perform their work, role-based access, business rules, validation logic, workflow transitions. **Primary source for frontend/UX stories** - look for current-process pain points and new-process requirements.
- **From Tech sessions**: Data model stories, API contracts, integration points, migration requirements, performance constraints, system boundaries. **Primary source for backend/infrastructure stories** - look for how the current system supports processes and what the new system must support.
- **From General sessions**: Cross-cutting requirements, scope decisions, stakeholder priorities.

### Generation Rules

**Hierarchy:**
- Features are high-level capability areas derived from discussion themes
- Every epic MUST belong to a feature
- Every story MUST belong to an epic
- Each story MUST have 1-2 acceptance criteria in Gherkin (Given/When/Then) format

**Traceability:**
- `sourceDiscussionIds` on features/epics/stories MUST reference actual discussion `id` values from the workshop's `workshops.json` entry
- Epic `sourceDiscussionIds` should use `{bucketId}/{discussionId}` format
- Each AC's `sourceDiscussionId` MUST be a valid discussion ID from the workshop
- Each AC's `sourceDiscussionComment` MUST be a concise (1 sentence) explanation of why that specific discussion is relevant to the AC

**Estimation (integration-aware):**
- Features and epics: `tShirtSize` from `XS | S | M | L | XL`
- Stories: `storyPoints` from Fibonacci sequence `1, 2, 3, 5, 8, 13`
- Base estimates on discussion content complexity, then apply integration tier adjustments from Phase 2.5:
  - Tier 3 system in `systemIntegrations`: +3-5 points over the base
  - Tier 2 system in `systemIntegrations`: +2-3 points over the base
  - Tier 1 system in `systemIntegrations`: +1-2 points over the base
  - Story touches 2+ Tier 2/3 systems: add +2 points on top of the highest single-system adjustment
- Epic-level rollup: if an epic contains 3+ stories with non-empty `systemIntegrations`, bump its `tShirtSize` up one level (XS->S, S->M, M->L, L->XL)
- Snap final story points to the nearest Fibonacci value after applying adjustments

**`systemIntegrations` field:**
- Every story MUST include a `systemIntegrations` array listing catalog `systemId` values the story depends on
- Empty array `[]` for pure UI/workflow stories with no system integration dependency
- Populated from the discussion's `integrations` array (Phase 2.5) - only include systems where the story's scope directly involves that integration
- Stories referencing a system with `<PRODUCT_SLUG>Strategy: "Replicate Adapter"` MUST include at least one AC validating adapter parity with legacy behavior
- Stories referencing a Tier 2+ system MUST include at least one AC covering the integration behavior

**Integration Story Decomposition (gravity-driven):**

For systems in the Critical Mass and High Orbit gravity tiers, the backlog MUST generate dedicated stories covering each distinct integration interface rather than collapsing all integration work into a single story. The gravity dimensions guide what stories to create:

**Critical Mass systems (gravity 15-20) - full decomposition:**

Use SAP (gravity 20, perfect scores across all dimensions) as the canonical reference for decomposition depth. SAP requires separate stories for:
- Legacy BAPI integration (TCP socket APIs for auto quotes, BPO, vendor management)
- SOAP web service integration (lockbox file processing, new integration pattern)
- CTRHIST staging table migration (ILS transaction data → GL assignment, 41K unmapped rows)
- Nightly BCS job integration (Concur invoice flow → ILS fee assessments)
- Lockbox file processing (Wells Fargo NCHFA BAI files through SAP)
- GL mapping and transaction code parity (magic numbers like '48-JP', '45', '46', '3000')
- Phase migration stories (Phase 1: maintain parity → Phase 2: deprecate legacy codes → Phase 3: deprecate CTRHIST)

Apply this pattern proportionally to other Critical Mass systems. Bank of Texas (gravity 15) needs separate stories for: bidirectional SFTP (NACHA/BAI inbound vs. positive pay/wire outbound), lockbox table parsing, and IVR accept/stop file generation. First Allegiance (gravity 15) needs stories for: nightly SFTP inbound (agent portal JSON/PDF), morning SFTP inbound (invoices/inspections zip files), nightly outbound files (Kessler, PRP portfolio), and BPO ordering workflow.

**High Orbit systems (gravity 10-14) - primary interface decomposition:**

Systems with Signal ≥ 3 (multiple protocols) get per-protocol stories. Systems with Signal < 3 may use a single story per primary interface but must cover bidirectional flows separately when both directions exist.

Example: Mitel IVR (gravity 14) needs stories for .NET SDK screen pop integration, accept/stop file generation, and call-recording-to-payment correlation (open question → spike story).

**Low Orbit systems (gravity 7-9) - standard stories:**

One integration story per system unless cross-domain-systems.md documents multiple distinct data flows. Each story must still have ACs covering the specific integration behavior.

**Satellite systems (gravity ≤ 6, Keep Manual) - no integration stories:**

These systems have no system-to-system integration. Do NOT create stories for NCHFA, Fannie Mae, PACER, FHA, USDA, Venminder, or any other system whose strategy is "Keep Manual" and whose only interaction is human-operated. They may appear as business rule context in other stories' ACs (e.g., "Given the loan is NCHFA-backed, When IVR accept file is generated, Then the loan is excluded from pay-by-phone eligibility").

**Architecture Feature Generation (Integration Infrastructure):**

Beyond business features derived from discussion themes, generate **architecture features** (`featureType: "architecture"`) for foundational integration infrastructure that business features depend on. These are derived from Phase 2.5 integration profiles, not individual discussions.

Generation triggers:

- Any Critical Mass system (gravity 15-20): dedicated architecture epic for its connectivity layer
- 2+ Tier 2/3 systems sharing an `integrationMethod`: shared adapter/framework epic
- 3+ integration-dependent business stories across Tier 2/3 systems: resilience & observability epic
- 5+ integration-dependent business stories total: integration testing epic

Architecture epic types:

| Epic Type | Trigger | Story Examples |
|---|---|---|
| **System Connectivity** | Per Critical Mass system | SAP: BAPI adapter, SOAP client, CTRHIST staging access; Bank of Texas: SFTP connection, NACHA/BAI parser |
| **Shared Adapter Framework** | 2+ systems sharing `integrationMethod` | SFTP adapter framework, API gateway configuration, EDI processing pipeline |
| **Data Infrastructure** | Systems with gravity Mass ≥ 4 | Schema definitions, transformation pipelines, mapping registries, unmapped data resolution |
| **Resilience & Observability** | 3+ integration stories across Tier 2/3 | Retry/backoff config, dead letter queues, health checks, integration dashboards |
| **Integration Testing** | 5+ integration stories | Per-protocol test fixtures, mock services, contract test framework, CI pipeline |

Architecture story estimation:

- Critical Mass system connectivity: 8 or 13 points
- Shared adapter frameworks: 5 or 8 points
- Resilience/observability and testing stories: 3 or 5 points
- Apply the same Fibonacci snap rule as business stories

Architecture feature traceability:

- `sourceDiscussionIds`: Reference Tech session discussions that informed the integration landscape. Fall back to discussions whose `systemsMentioned` entries drove the feature.
- `systemIntegrations` on architecture stories: List the systems the infrastructure serves. Build-order dependencies between architecture and business stories are inferred by matching `systemIntegrations` entries - a business story integrating with SAP implicitly depends on the SAP connectivity architecture stories.
- `businessValue`: Use the development team or platform team as the role (e.g., "As a development team, I want a reliable SFTP adapter framework so that SFTP-dependent business stories can be built on a tested, reusable foundation").

**Prioritization:**
- `priority` values: `critical | high | medium | low`
- Base priority on discussion urgency, user pain points, and dependencies mentioned in the content

**Quality checks before writing:**
- Every `sourceDiscussionId` and `sourceDiscussionIds` entry exists in the workshop
- No orphan epics or stories (all have parents)
- No duplicate titles within the same level
- Every story has at least 1 AC
- Every feature, epic, and story has a `businessValue` statement
- Every `systemIntegrations` entry maps to a valid `systemId` in `system-catalog.json`
- No Tier 2+ integration referenced in discussion `integrations` arrays should be absent from ALL stories across the backlog - if a Tier 2+ system appears in discussion context, at least one story must cover it
- Every story with a `<PRODUCT_SLUG>Strategy: "Replicate Adapter"` system in its `systemIntegrations` has an AC for adapter parity validation
- **Gravity decomposition coverage**: Critical Mass systems (gravity 15-20) must have stories covering each distinct integration interface listed in `cross-domain-systems.md` - verify no documented interface is missing from the backlog
- **Gravity decomposition coverage**: High Orbit systems (gravity 10-14) with Signal ≥ 3 must have per-protocol stories
- **Satellite exclusion**: No story has a `systemIntegrations` entry for a Satellite-tier (gravity ≤ 6) system with strategy "Keep Manual"
- **Bidirectional coverage**: Systems with documented bidirectional data flows (e.g., Bank of Texas SFTP inbound/outbound, SAP Concur bidirectional SFTP) must have separate stories covering each direction for Critical Mass systems, or explicit ACs covering both directions for High Orbit systems
- **Architecture feature existence**: At least one architecture feature (`featureType: "architecture"`) must exist when the backlog contains any Critical Mass systems or 3+ Tier 2/3 integration-dependent business stories
- **Architecture trigger coverage**: Every Critical Mass system has a dedicated System Connectivity epic in an architecture feature; shared adapter epics exist when 2+ systems share an `integrationMethod`; resilience and testing epics exist when their thresholds are met
- **Architecture-business dependency coherence**: Every `systemIntegrations` entry on a business story that references a Critical Mass or High Orbit system must have a corresponding architecture story covering that system's infrastructure

### Assembly

After all feature partials are generated, assemble them into the final seed:

```javascript
const seed = { workshopId, features: files.map(f => JSON.parse(readFileSync(f))) };
writeFileSync(`api/xd-backlog/data/backlog-seeds/${workshopId}.json`, JSON.stringify(seed, null, 2));
```

Validate totals (features, epics, stories, ACs, discussion coverage) and report.

---

## Phase 4: Refinement (Integrated into Phase 3)

Cross-session refinement is **integrated into the Phase 3 generation** rather than run as a separate pass. Each feature's generation prompt includes context from all relevant session types, enabling cross-references during initial generation.

After assembly, do a quick validation pass:
- Verify all 19 discussions (or however many exist) are referenced at least once
- Flag any discussion IDs that appear in zero items
- Confirm no duplicate story titles across features

If gaps are found, update the relevant partial and reassemble. Otherwise, proceed.

---

## Phase 5: User Approval Gate

**STOP and present a summary to the user.**

Display:
1. Total counts: features, epics, stories, acceptance criteria
2. Feature list with epic and story counts per feature:
   ```
   Feature: "Bankruptcy Case Management" (4 epics, 12 stories, 24 ACs)
   Feature: "Payment Processing" (3 epics, 8 stories, 16 ACs)
   ...
   ```
3. Session type distribution of stories:
   ```
   Stories sourced from: ODR (28), Tech (15), Prototype (8), General (3)
   ```
4. Discussion coverage: which discussions were referenced and which (if any) were not referenced by any item
5. Integration coverage by gravity tier:
   ```
   Integration coverage:
     Critical Mass (15-20):
       sap (gravity 20): 7 stories [BAPIs, SOAP, CTRHIST, BCS job, lockbox, GL mapping, phase migration]
       bank-of-texas (gravity 15): 3 stories [SFTP inbound, SFTP outbound, lockbox parsing]
       first-allegiance (gravity 15): 4 stories [agent portal SFTP, invoice SFTP, outbound files, BPO]
     High Orbit (10-14):
       mitel-ivr (gravity 14): 3 stories [SDK integration, accept/stop files, call correlation spike]
       ndc (gravity 13): 2 stories [adapter replication, data sync]
       concur (gravity 12): 2 stories [SFTP bidirectional, approval workflow]
     Low Orbit (7-9):
       parascript (gravity 9): 1 story
       federal-reserve (gravity 7): 1 story
     Satellite (≤6, excluded):
       nchfa, fannie-mae, pacer, fha, usda, venminder (Keep Manual - no stories)
     Workflow automation: friedman-bartolo (1 story), mclarens (1 story)
     Filtered (noisy):   teams, confluence, excel, word (not counted)
   ```
   Flag any Critical Mass or High Orbit system whose documented integration interfaces are not fully covered by stories.
   Flag any Satellite/Keep Manual system that incorrectly appears in a story's `systemIntegrations`.
6. Architecture feature summary:
   ```
   Architecture features:
     "Integration Platform - SAP" (2 epics, 7 stories)
       System Connectivity: BAPI adapter (13), SOAP client (8), CTRHIST staging (8), ...
       Data Infrastructure: GL mapping registry (8), unmapped data resolution (5)
     "Integration Platform - SFTP" (1 epic, 3 stories)
       Shared Adapter Framework: SFTP adapter framework (8), NACHA parser (5), BAI parser (5)
     "Integration Resilience & Testing" (2 epics, 5 stories)
       Resilience & Observability: retry config (5), health checks (3), dashboards (3)
       Integration Testing: contract test framework (5), mock services (3)
   Architecture-business dependencies:
     SAP connectivity → 12 business stories depend on this
     SFTP adapter → 6 business stories depend on this
   ```
   Flag any Critical Mass system missing a dedicated architecture epic.
   Flag any trigger threshold met but missing its architecture epic (shared adapter, resilience, testing).
7. Partial files listing for iterative editing

Ask: "Does this backlog structure look correct? Would you like to adjust any features, add/remove items, or change priorities before proceeding?"

- If approved, proceed to Phase 6
- If changes requested, iterate on the relevant partial file(s), reassemble, and re-present
- If aborted, stop

---

## Phase 6: Diff Against Live Data

Check if there is existing data in DynamoDB that may contain manual edits worth preserving.

1. Determine the API URL:
   - Check for `API_URL` environment variable
   - Default: `https://8vclo1a4pd.execute-api.us-west-2.amazonaws.com`
2. Fetch existing items: `GET {API_URL}/workshops/{workshopId}/items`
3. If the response is empty or the request fails (API not deployed), inform the user and skip to Phase 9

For each existing live item, compare against the **previous** seed file (if one exists at `api/xd-backlog/data/backlog-seeds/{workshopId}.json` in git). Match live items to seed items by `displayId` (e.g., `BK-1`, `BK-E1`, `BK-S1`).

**Fields to check for user-made edits:**

| Field | How to detect edit |
|---|---|
| `title` | Text differs from seed title |
| `description` | Text differs from seed description |
| `prioritization.priority` | Differs from seed priority |
| `prioritization.businessValue` | Non-empty (seed doesn't set this by default) |
| `estimation.tShirtSize` | Differs from seed tShirtSize |
| `estimation.storyPoints` | Differs from seed storyPoints |
| `sourceDiscussionIds` | List differs from seed (added or removed discussions) |
| `acceptanceCriteria` | Count changed, or any criterion's given/when/then text differs |
| `status` | Advanced beyond `draft` |
| `jira.jiraKey` | Non-empty (Jira link was established) |

**Jira precedence rule**: If a live item has a `jira.jiraKey`, Jira is the system of record. That item's data in the live system (title, description, status, estimation, prioritization, ACs, sourceDiscussionIds) takes precedence over the generated seed and MUST be merged back. The `jiraKey` MUST be preserved in the seed file so re-seeding recreates the item with the Jira link intact.

**Items in live data but NOT in old seed**: These were manually created in the UI. Flag for user decision.

Present a diff report showing only items with meaningful changes. Explicitly highlight any Jira-linked items and their precedence status. If no edits detected, say so and proceed.

---

## Phase 7: Merge Edits Into Seed

For each detected edit, offer to merge the live value into the **new** seed file:

- **Updated `priority`**: Overwrite the seed value
- **Updated `storyPoints` or `tShirtSize`**: Overwrite the seed value
- **`businessValue` set**: Add to the seed item (field: `businessValue` on the story/epic/feature)
- **Modified `sourceDiscussionIds`**: Merge: keep the new seed's discussion links AND any live-added links not already present
- **Modified `acceptanceCriteria`**: Replace the seed's AC array with the live version (strip the `id` field since seeding regenerates IDs)
- **Manually created items** (in live, not in seed): Ask the user whether to incorporate them into the seed file under the appropriate parent, or discard

**Jira-linked items** (live item has `jira.jiraKey`):

1. **Auto-merge all fields** from the live item into the seed (title, description, priority, estimation, ACs, businessValue, sourceDiscussionIds, status). Jira is authoritative - these edits are NOT optional.
2. **Preserve the `jiraKey`** in the seed file by setting `"jiraKey": "<PROJECT_KEY>-XXX"` on the corresponding seed item. The seed script passes this through to the API, so re-seeding recreates the item with the Jira link (`jiraSyncStatus: synced`).
3. **No orphaning**: Because the `jiraKey` is stored in the seed, clearing and re-seeding produces an equivalent item linked back to the same Jira ticket. The Jira ticket itself is unchanged.
4. If a Jira-linked item exists in live data but has no match in the seed, ask the user whether to add it to the seed (preserving the link) or skip it entirely.

Apply the chosen merges to the seed file at `api/xd-backlog/data/backlog-seeds/{workshopId}.json`.

---

## Phase 8: Merge Approval Gate

If any merges were applied in Phase 8:

1. Show the specific changes made to the seed file
2. Ask: "These edits from live data have been merged into the seed file. Proceed with clearing and re-seeding?"
3. If approved, proceed to Phase 9
4. If rejected, allow the user to adjust and re-present

If no merges were needed (no edits detected), skip this gate.

---

## Phase 9: Clear and Seed

Run the seeding process from `api/xd-backlog/`:

```bash
cd api/xd-backlog && npx tsx scripts/seed-backlog.ts {workshopId}
```

This will:
1. Delete all existing backlog items for the workshop
2. Create features, then epics (linked to features), then stories (linked to epics) via the API
3. Items with a `jiraKey` in the seed are recreated with that Jira link intact (`jiraSyncStatus: synced`, GSI2 index populated)
4. Print a summary of created items

If the command fails:
- Check if `aws sso login` is needed (common auth issue)
- Check if the API is deployed
- Surface the error and suggest remediation

After successful seeding, inform the user:

> **Backlog seeded successfully.**
>
> - Seed file: `api/xd-backlog/data/backlog-seeds/{workshopId}.json`
> - To re-seed later: `cd api/xd-backlog && npm run seed -- {workshopId}`
> - To view in the prototype: navigate to the workshop's Backlog tab
> - To sync with Jira later: use `/create-jira-ticket`

---

## Session Type Reference

Quick reference for how session types map to backlog generation:

| Session Category | Story Focus | Typical Story Types |
|---|---|---|
| **Prototype** | UI demos, user feedback, design decisions | Frontend: navigation flows, form layouts, visual presentation |
| **ODR (Observation)** | User processes, pain points, workflow requirements | Frontend: user workflows, role-based access, validation UX, business rule enforcement in UI |
| **Tech** | System architecture, APIs, data models, integrations | Backend: data models, API contracts, integrations, migrations, system constraints |
| **General** | Scope, priorities, cross-cutting concerns | Cross-cutting: NFRs, security, accessibility, reporting |

---

## Do NOT

- Create Jira tickets (use `/create-jira-ticket`)
- Modify `workshops.json` (use `/process-transcript` to add sessions)
- Deploy infrastructure
- Generate work estimates (time, sprints, velocity)
- Invent discussion content not present in the source files
