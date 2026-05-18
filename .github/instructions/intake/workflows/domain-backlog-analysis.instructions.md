---
applyTo: "**"
---

# Domain Backlog Analysis

Unified skill for domain formalization. Implements the [domain-backlog-formalization-guide.md](docs/backlogs/00-backlog-ref-docs/domain-backlog-formalization-guide.md) with human review gates at each stage.

## Execution Model: Hybrid OpenSpec + Skill

This skill defines the **what** (phases, artifacts, classification rules). OpenSpec provides the **how** (persistence, resumability, cross-conversation tracking).

**For each domain formalization**:
1. Create an OpenSpec change: `openspec/changes/add-{code}-domain-backlog/`
2. Scaffold `proposal.md`, `tasks.md`, `design.md` per the [analysis rationale](docs/backlogs/00-backlog-ref-docs/skill-vs-openspec-analysis.md)
3. Execute phases across multiple conversations - each gate is a natural conversation boundary
4. Resume by reading `tasks.md` to find current phase, then read on-disk artifacts from prior phases

**Do NOT** attempt to run all 7 phases in a single conversation. Context loss and drift are expected beyond Phase 3 in a single session.

**Reference materials** (always read before starting):
- [reference.md](reference.md) - 26-column schema, complexity model, classifications, domain paths
- BK schema: `docs/backlogs/01-bankruptcy/bk-backlog-schema.md`
- ESC feature map: `docs/backlogs/02-escrow/escrow-backlog-feature-map.md`

## Four Enhanced Capabilities

### 1. Accuracy Validation Loop

A dedicated review agent runs after Phase 3b (full validation of every item) and after Phase 4 (spot-check validation, escalating to full if issues found).

**Per item, the validator checks**:
- **Source traceability**: can the item be traced to a specific session, transcript quote, or KB result?
- **Classification accuracy**: does automation type, complexity, priority, and service ownership match source material?
- **Description fidelity**: does the description reflect what the SME actually said?
- **AC grounding**: are acceptance criteria tied to specific business rules from sessions?

Items that fail traceability get `ReconciliationStatus: REVIEW`. Output: `{code}-validation-report-phase-{N}.md`.

### 2. KB-First Resolution at Every Decision Point

Goes beyond the always-applied `kb-enrichment.mdc` rule. Every task in `tasks.md` includes explicit KB query subtasks. The validation agent also verifies KB Enrichment Logs are populated, not just templated.

**Mandatory pattern**: Identify gap -> Query KB -> Evaluate relevance -> If relevant: inline with attribution -> If insufficient: escalate to user with what KB returned.

Applies to: feature boundaries, automation type classification, service ownership, priority, complexity, cross-domain dependencies.

### 3. OOUX-Grounded Backlog Items

Each domain has an OOUX analysis produced by the design team at `docs/xd-playground/{Domain}/xd-artifacts/{domain}-ooux-analysis.md`. These are **read-only design team artifacts** - never modify or extend them.

**How OOUX feeds into phases**:
- Phase 2: Inventory OOUX objects, CTAs, cross-domain relationships, RBAC roles
- Phase 3a: Map objects to features (each object should have a home feature)
- Phase 3b: Map CTAs to epics/stories directly in CSV rows; use attributes/validations to ground acceptance criteria
- Phase 4: Map objects to data entities for architecture alignment; flag OOUX objects/CTAs with no backlog coverage as gaps

The end-to-end OOUX visual at `docs/xd-playground/system-visual/end-to-end-ooux-visual.html` provides cross-domain object context.

### 4. Tiered Cross-Domain Boundary Analysis

A `{code}-cross-domain-boundary-review.md` is created in Phase 1 and updated at every subsequent phase. Uses the [template](docs/backlogs/00-backlog-ref-docs/cross-domain-boundary-review-template.md) based on the [LM boundary review pattern](docs/backlogs/10-loss-mitigation/lm-cross-domain-boundary-review-DRAFT.md).

**Critical: Existing boundary reviews as input**. Before creating the boundary review, scan `docs/backlogs/*/` for any existing `*-cross-domain-boundary-review*.md` files from previously formalized domains. These contain boundary decisions that reference the current domain and must be ingested as starting context.

**Two-tier boundary approach** (optimized from v1.0 retrospective - LSS/LM/PP runs):

- **Tier 1 (Phase 3a, blocks GATE 3)**: Adjacent domains identified in the formalization guide scope - typically 5-8 domains with direct feature overlap, scope ambiguity, or significant event contracts. These boundaries influence feature decomposition decisions.
- **Tier 2 (Phase 3b parallel track, available at GATE 4)**: Remaining 15-18 domains with minimal or no interaction. Documented as concise boundary notes (relationship type + 2-3 key rules). Runs as a background agent during Phase 3b CSV generation.

**Rationale**: LSS and LM data shows every GATE 3 feature-scope decision involved an adjacent domain. No feature decision was ever influenced by a low-interaction domain. Full 23-domain completeness is required for the final boundary review but not for feature approval.

**If a Tier 2 domain reveals unexpected interaction**: Caught at GATE 4 where the full boundary review is presented alongside architecture alignment - one gate later than ideal but before any downstream work depends on it.

**Per-phase boundary work**:
- Phase 1: Read all existing `*-cross-domain-boundary-review*.md` from other domains. Initialize with adjacent domains from formalization guide plus any boundaries already documented by other domains that reference this domain.
- Phase 2: Flag cross-domain sessions, note event contracts mentioned
- Phase 3a: **Tier 1 only** - full boundary sections for adjacent/high-interaction domains. Identify which domains are Tier 2 for the parallel scan.
- Phase 3b (parallel track): Tier 2 boundary scan for remaining domains. Per epic, identify event publishers/consumers.
- Phase 4: Merge Tier 2 results. Validate event contracts against architecture docs; flag 3+ service epics. Flag boundary gaps (events with no subscriber, entities with no owner).
- Phase 5: Reconcile running log into formalized domain backlog updates.

All 23 other domains get boundary sections by GATE 4. The Section 6 summary table must show complete coverage before GATE 4.

## When to Use

- Formalizing a new domain into the Domain > Feature > Epic > Story hierarchy
- Building or updating a domain backlog CSV and feature map
- Running architecture alignment and gap analysis for a domain
- Generating TDD prerequisites for the domain-tech-design skill
- Checking prototype coverage for a domain

## Prerequisites

- AWS CLI access for KB queries (`required_permissions: ["all"]`)
- Atlassian MCP authenticated (for Confluence source check and optional sync)
- Cloud ID: `b2337559-d66e-4f18-9f0f-be409d56ac32` (snsc-team)
- OpenSpec CLI installed (`npm install -g @fission-ai/openspec@latest`)

## Workflow

7 phases, 4 blocking review gates, 1 full validation + 1 spot-check validation. The orchestrator agent owns gates and user communication. Subagents handle parallelizable work via the Task tool.

> **Optimization note (v2.0, 2026-04-09)**: Reduced from 9 phases / 6 gates based on LSS, LM, and PP retrospectives. Key changes: (1) tiered boundary analysis defers Tier 2 to parallel track, (2) architecture alignment and gap analysis merged into single phase with single gate, (3) prototype coverage, registry update, Confluence sync, and cross-domain reconciliation merged into finalization phase, (4) architecture pre-scan runs in parallel with CSV generation. Estimated ~2h 10min vs ~3h 30min prior.

```mermaid
flowchart TD
    P1[Phase 1: Domain Resolution + Scope Lookup] --> G1{GATE 1: Confirm scope + run mode}
    G1 -->|Approved| P2[Phase 2: Discussion Discovery]
    P2 --> G2{GATE 2: Validate sessions}
    G2 -->|Approved| P3a[Phase 3a: Feature Decomposition]
    P3a --> G3{GATE 3: Approve feature list + Tier 1 boundaries}

    G3 -->|Approved| P3b_tracks

    subgraph P3b_tracks [Phase 3b: Three Parallel Tracks]
        direction LR
        TrackA[Track A: CSV Generation]
        TrackB[Track B: Tier 2 Boundary Scan]
        TrackC[Track C: Architecture Pre-Scan]
    end

    P3b_tracks --> Assemble[Assemble + Validate]
    Assemble --> G4{GATE 4: Review backlog + validation + boundaries}

    G4 -->|Approved| P4[Phase 4: Architecture Alignment + Gap Analysis]
    P4 --> SpotCheck[Spot-Check Validation]
    SpotCheck --> G5{GATE 5: Review alignment + gaps + TDD prereqs}

    G5 -->|Approved| P5[Phase 5: Finalization]
    P5 --> G6{GATE 6: Approve boundary updates + publish}
```

**Gate pattern**: Present summary, ask for approval, STOP. Do not proceed until user explicitly approves. Use AskQuestion for structured decisions.

**Boundary analysis**: Runs continuously. The `{code}-cross-domain-boundary-review.md` is updated at every phase, not just Phase 5.

---

### Phase 1: Domain Resolution

1. Read [domain-registry.csv](docs/backlogs/00-backlog-ref-docs/domain-registry.csv)
2. Read the target domain's **scope description** from [domain-backlog-formalization-guide.md](docs/backlogs/00-backlog-ref-docs/domain-backlog-formalization-guide.md) - extract scope, cross-domain touchpoints, source evidence. **Read-only context** - domain scopes are locked; never redefine them.
3. Accept input: single domain code (e.g., `PP`) or `all`
4. Check existing outputs - offer run mode if outputs exist (see [reference.md](reference.md) incremental update section)
5. Ingest existing artifacts: PRDs/epics in `requirements/features/{domain}/`, existing analysis docs, Confluence pages via MCP
6. Resolve canonical paths from [reference.md](reference.md) domain path table
7. KB query: domain context and any prior decisions
8. **Scan for existing boundary reviews**: Glob `docs/backlogs/*/**cross-domain-boundary-review*.md` to find boundary reviews from previously formalized domains. Read each and extract any boundary sections that reference the current domain. These become pre-seeded boundaries in the new review.
9. Initialize `{code}-cross-domain-boundary-review.md` from [template](docs/backlogs/00-backlog-ref-docs/cross-domain-boundary-review-template.md) with: (a) adjacent domains from formalization guide scope, (b) pre-seeded boundaries from step 8

**ASK** if user didn't specify a domain code: present the registry and ask which domain(s).

> **GATE 1**: Present domain name/code, resolved vs. missing paths, adjacent domains, phases that will run, missing source material, run mode (skip/incremental/full).
> **STOP.** Wait for approval.

---

### Phase 2: Discussion Discovery

Launch up to 4 parallel agents via Task tool:

| Agent | Type | Task |
|-------|------|------|
| **discover-discussions** | `explore` | Scan `docs/discussions/{Domain}/` + cross-domain dirs |
| **discover-workshops** | `explore` | Scan `workshops.json` for keyword/topic matches |
| **discover-confluence** | `generalPurpose` | Search Confluence via MCP for existing domain pages |
| **kb-enrichment** | `generalPurpose` | KB queries for domain context (`required_permissions: ["all"]`) |

Orchestrator merges results into unified session inventory. Include `requirements/features/{domain}/` artifacts from Phase 1.

**ASK** if session is ambiguous (could belong to multiple domains) or if very few sessions found (<3).

> **GATE 2**: Present session table (date, name, type, key topics), counts by category, cross-domain sessions, KB summary.
> **Material sufficiency assessment**: Report total unique sessions, sessions with actionable requirements (vs. informational-only), estimated feature coverage breadth. If fewer than 3 sessions with actionable content, or if major scope areas from the formalization guide have zero session coverage, recommend pausing and requesting additional source material before proceeding.
> **STOP.** Ask: "All relevant sessions included? Any to add or exclude? Is session coverage sufficient to proceed?"

---

### Phase 3a: Feature Decomposition

Using the domain scope (from formalization guide) and session content, propose the feature list. For each feature:
- Feature ID and name
- 1-2 sentence description
- Dominant automation type
- Key source sessions

KB query per uncertain feature boundary. For each feature, check overlap with other domain scopes. Update boundary review with feature-level scope decisions.

**Tier 1 boundary analysis** (required before GATE 3):
1. Identify adjacent/high-interaction domains from formalization guide scope (typically 5-8)
2. For each Tier 1 domain, document full boundary sections: relationship type, key rules, directional event contracts, affected features, KB sources
3. KB query per domain where the interaction is unclear
4. Update the mermaid interaction diagram to show Tier 1 domains
5. List Tier 2 domains (remaining 15-18) with a one-line interaction summary each, queued for the Phase 3b parallel scan

**ASK** for ambiguous feature boundaries, cross-domain scope questions, or naming options.

> **GATE 3**: Present proposed feature hierarchy, descriptions, uncertain scope items, Tier 1 boundary decisions, and the Tier 2 domain queue.
> **STOP.** Ask: "Does this feature breakdown match your understanding? Features to add, remove, merge, or rename?"

---

### Phase 3b: Epic/Story Detailing + CSV (Schema-First, Three Parallel Tracks)

After GATE 3 approval, generate the domain-specific schema before launching parallel tracks.

**Direct-to-CSV generation** - no intermediate markdown. Each parallel agent reads source sessions, OOUX analysis, KB results, and the approved feature list, then produces CSV rows directly per the domain-specific schema.

> **Design decision (LSS retrospective, 2026-04-09)**: Earlier runs generated intermediate batch epic markdown files that were then transformed into CSV. This duplicated decomposition work and introduced drift. The streamlined flow produces CSV directly from source material, with open questions and dependency analysis captured in dedicated artifacts instead.

#### Pre-Step: Domain Schema Generation (blocks Track A)

Before launching parallel tracks, the orchestrator generates `{code}-backlog-schema.md` in `docs/backlogs/{NN}-{domain-slug}/`. This schema is the authoritative contract for all Track A agents.

**Inputs**: BK schema reference (`bk-backlog-schema.md`), approved feature list from GATE 3, architecture doc (for OwningService values), formalization guide scope (for domain-specific business rules and roles), KB context from Phase 2.

**Schema contains**:
- 26-column table with domain-specific allowed values (DomainID, Domain name, FeatureID range, OwningService enum)
- Blank cell rules by ItemLevel (which columns MUST be empty at each level)
- Domain-specific complexity dimensions (regulatory risk examples for this domain)
- Domain-specific business rules (from formalization guide scope and sessions)
- Roles for description user stories (from discovery sessions)
- ItemLevel classification rules
- ReleaseWave mapping rules
- AC guidelines with domain-specific field names and business rules

**Pattern**: Adapt from BK schema (`bk-backlog-schema.md`), replacing BK-specific values with the target domain's values. The blank cell rules and structural rules are standard; domain-specific sections are: column 1-2 values, column 4 ID range, column 19 OwningService enum, complexity regulatory risk examples, domain-specific rules section, and description role list.

#### Track A: CSV Generation (critical path)

Launch up to 4 parallel agents (split by feature batch, 3 features per agent). Each agent:
- Reads source sessions, OOUX analysis, and KB context for its assigned features
- Extracts epics/stories and classifies each row (automation type, legacy/new, priority, complexity, owning service)
- Maps OOUX CTAs to items; uses OOUX attributes/validations to ground acceptance criteria
- Generates Gherkin ACs from session business rules
- Identifies event publishers/consumers across domains per epic
- Produces a batch CSV file with 26-column rows

**What each agent receives** (orchestrator prepares):
- **Domain-specific schema** (`{code}-backlog-schema.md`) as the primary contract for column definitions, blank cell rules, allowed values, and formatting
- Approved feature list with IDs, names, descriptions, dominant automation types
- File paths to relevant session summaries, OOUX analysis, architecture docs
- Pre-computed feature-level data: FeatureAutomationType, ReleaseWave, Feature-level AcceptanceCriteria guidance
- Story classification criteria (when to use ItemLevel=Story vs Epic)
- Post-Go-Live item list (if known from Phase 3a decisions)

**What each agent returns**: A batch CSV file + a structured list of open questions, assumptions, and dependency findings.

**Selective story decomposition**: After epic generation, identify epics with **Critical priority + High complexity**. Decompose each qualifying epic into 3-8 stories (ItemLevel=Story). Each story should be an independently testable, estimatable unit with Low or Medium complexity.

#### Track B: Tier 2 Boundary Scan (parallel, non-blocking)

Single agent scans the 15-18 Tier 2 domains identified in Phase 3a:
- For each domain: document boundary section with relationship type, key rules, affected features
- KB query per domain where interaction is unclear
- Domains with minimal interaction get concise boundary notes
- Update mermaid diagram to show all 23 domains
- Replace unformalized domain log with complete Domain Boundary Coverage Summary table

**Returns**: Updated boundary review sections for Tier 2 domains.

#### Track C: Architecture Pre-Scan (parallel, non-blocking)

Launch up to 2 parallel agents:

| Agent | Type | Task |
|-------|------|------|
| **arch-feature-services** | `generalPurpose` | Map each approved feature to architecture service boundaries, identify domain events per feature, build cross-domain dependency skeleton |
| **prototype-scan** | `explore` | Map prototype pages in `docs/xd-playground/` to features, identify coverage gaps |

**Returns**: Feature-level service ownership map, prototype coverage map, cross-domain dependency skeleton. These pre-compute Phase 4 work that doesn't require epic-level detail.

#### Assembly (after all tracks complete)

Orchestrator assembles Track A outputs into `docs/backlogs/{NN}-{domain-slug}/`:
- `{code}-backlog-feat-{NNN}-{NNN}.csv` - Per-feature batch CSVs (direct agent output)
- `{code}-backlog-v1.csv` - **Consolidated CSV** (header once + domain row + all rows from batch files)
- `{code}-backlog-feature-map.md` - Hierarchy with descriptions

Note: `{code}-backlog-schema.md` was generated in the Pre-Step and may be updated here if CSV generation revealed new OwningService values or domain-specific rules not anticipated during schema creation.

Orchestrator merges Track B boundary results into `{code}-cross-domain-boundary-review.md`. Merges Track C pre-scan results into working notes for Phase 4.

Update boundary review with epic-level event contracts and entity ownership from Track A. KB query per ambiguous classification decision.

**After CSV assembly, run the Accuracy Validation Loop** on every backlog item - validating against source sessions directly, not against intermediate artifacts. Produce `{code}-validation-report-phase-3b.md`. Flag unanchored items as `ReconciliationStatus: REVIEW`.

**ASK** for unclear priority, automation type, owning service, or release wave assignments.

> **GATE 4**: Present totals (features/epics/stories), distributions, validation report summary, full boundary review (Tier 1 + Tier 2 merged), Track C pre-scan findings, open questions.
> **Confirm**: All 23 domains have boundary documentation in the coverage summary table.
> **STOP.** Ask: "Review feature map, backlog, validation findings, and boundary review. Classification changes, missing epics, or scope adjustments?"

See [reference.md](reference.md) for the 26-column schema, complexity model, classification definitions, schema adaptation rules, and Sankey HTML constraints.

---

### Phase 4: Architecture Alignment + Gap Analysis

Combined phase using Track C pre-scan results as a head start. The feature-level service mapping and prototype coverage from Track C are refined with epic-level detail from the CSV.

#### Architecture Alignment

Launch up to 3 parallel agents:

| Agent | Type | Task |
|-------|------|------|
| **arch-service-events** | `generalPurpose` | Refine service ownership mapping (epic-level) + domain event coverage. Start from Track C feature-level map. |
| **arch-data-states** | `generalPurpose` | Data entity CRUD coverage + state machine coverage |
| **gap-analysis** | `generalPurpose` | Cross-reference PRDs, ODR/workshop sessions, architecture docs, prototype screens against backlog. Flag coverage gaps. |

Orchestrator assembles:
- `{code}-arch-alignment-{date}.md` - Full analysis
- `{code}-arch-alignment-{date}.html` - Interactive visualization (complexity-tier color coding)
- `{code}-cross-domain-dependencies.md` - Cross-domain dependency map with Mermaid diagrams. Reference: `docs/backlogs/09-collections/col-cross-domain-dependencies.md`
- `{code}-gap-analysis.md` - Categorized gaps (coverage, scope, technical, process)
- `{code}-tdd-prerequisites.md` - Maps to [domain-tech-design](../../.cursor/skills/domain-tech-design/SKILL.md) Phases 4-5

Validate event contracts from boundary review against architecture docs. Flag epics spanning 3+ services. Update boundary review. KB query per architecture gap.

Flag boundary gaps: events with no subscriber, entities with no clear owner, handoffs with no backlog coverage in either domain. Flag OOUX objects/CTAs with no backlog coverage.

#### Spot-Check Validation

Run a **20% sample validation** on architecture alignment and gap findings (select items proportionally across features). Per sampled item, apply the same 4-check validation as the full loop (source traceability, classification accuracy, description fidelity, AC grounding).

- **If spot-check passes** (0 Critical, <=2 Warning): Produce `{code}-validation-report-phase-4.md` with spot-check results. Proceed.
- **If spot-check fails** (any Critical or 3+ Warning): Escalate to **full validation loop** on all items. Produce full report. Flag issues for GATE 5.

**ASK** for architecture capabilities with no backlog coverage, or epics spanning 3+ services.

> **GATE 5**: Present alignment, gap list, boundary gaps, complexity upgrades, TDD prerequisites, validation report, cross-domain dependencies.
> **STOP.** Ask: "Should any gaps become new epics? Restructuring recommendations to accept or reject?"

---

### Phase 5: Finalization

Combined phase covering prototype coverage, supplementary artifacts, registry update, Confluence sync, and cross-domain reconciliation. No intermediate gates - runs as a single pass with one final gate.

#### 5a. Prototype Coverage
- Populate `PrototypeURL` column in backlog CSV from Track C prototype scan results
- Flag features/epics with no prototype coverage

#### 5b. Supplementary Artifacts
Generate all remaining deliverables from the finalized CSV:
- `{code}-backlog-changelog.md` - Version history
- `{code}-epic-dependency-map.md` - Sprint wave sequencing with Mermaid dependency graph
- `{code}-story-classification-analysis.md` - Classification by automation type, legacy/new, priority
- `{code}-estimation-analysis-{date}.md` - Estimation posture: no story points; complexity and owning-service rollups
- `{code}-estimation-analysis-{date}.html` - **Interactive Sankey (Plotly)** + stat cards (see [reference.md](reference.md) for Sankey spec)
- `{code}-backlog-sankey-{date}.html` - Interactive Plotly.js Sankey visualization (Domain->Feature->Epic flow)
- `{code}-backlog-assumptions-risks.md` - Consolidated open questions, assumptions, architecture gaps

#### 5c. Registry Update
- Update `BacklogStatus`, `StatusDate`, `FeatureMapPath`, `Features`, `Epics` counts in `domain-registry.csv`

#### 5d. Cross-Domain Reconciliation
1. Finalize `{code}-cross-domain-boundary-review.md` - resolve all "TBD" entries
2. For each formalized domain: propose `CrossCutting` and `Dependencies` column updates from boundary findings
3. For each unformalized domain with boundary entries: log as input for future formalization
4. See [reference.md](reference.md) for backfill rules.

#### 5e. Confluence Sync (Optional)
Never auto-push. See [reference.md](reference.md) for sync protocol.

> **GATE 6**: Present full boundary review, proposed cross-domain backlog updates, supplementary artifacts, final deliverable summary.
> **ASK**: "Approve boundary updates to formalized domain backlogs? Push to Confluence?"

---

## Agent Orchestration

The orchestrator owns all gates and user communication. Subagents handle parallel work.

**Split strategy for Phase 3b Track A**:
- <= 4 features: 1 agent per feature
- 5-8 features: 2 agents (3-4 features each)
- 9+ features: 3-4 agents (3 features each)
- Max 4 concurrent across all three tracks (Track A gets priority; Tracks B and C share remaining slots)

**Subagent receives**: Domain name/code, approved feature list with pre-computed feature-level data, file paths to source sessions and OOUX analysis, domain-specific schema (`{code}-backlog-schema.md` generated in Phase 3b Pre-Step), story classification criteria, CSV formatting rules, explicit return format.

**Subagent returns**: Batch CSV file (direct write to disk) + structured list of open questions, assumptions, and dependency findings. No intermediate markdown.

**Multi-domain (`all`)**: Sequential per domain (gates require user attention). Internal parallelization still applies per domain.

---

## Key Constraints

- **Domain scopes are locked** - never redefine; use formalization guide scope as read-only context
- **IDs are immutable** - never reassign published FeatureIDs or EpicIDs
- **No story points** - use 7-dimension complexity model (Low/Med/High composite)
- **No AI-generated estimates** - per `no-estimates.mdc` workspace rule
- **26-column CSV schema is standard** - only OwningService, ReconciliationStatus, and domain-specific rules vary per domain
- **BK and ESC are reference implementations** - always read `bk-backlog-schema.md` (not the CSV) for column definitions, blank cell rules, and AC format before starting a new domain; for Sankey HTML, use `docs/backlogs/02-escrow/escrow-estimation-analysis-2026-03-27.html` or `docs/backlogs/05-payment-processing/pp-estimation-analysis-2026-04-07.html` as templates

## Additional Resources

- Complexity model, CSV schema, classification definitions: [reference.md](reference.md)
- BK schema reference: `docs/backlogs/01-bankruptcy/bk-backlog-schema.md`
- ESC feature map reference: `docs/backlogs/02-escrow/escrow-backlog-feature-map.md`
- Cross-domain boundary review template: `docs/backlogs/00-backlog-ref-docs/cross-domain-boundary-review-template.md`
- LM boundary review (reference pattern): `docs/backlogs/10-loss-mitigation/lm-cross-domain-boundary-review-DRAFT.md`
- Skill vs OpenSpec analysis: `docs/backlogs/00-backlog-ref-docs/skill-vs-openspec-analysis.md`
- Epic template (if PRDs needed later): `docs/templates/epic-template-v2.md`
- KB enrichment protocol: `.cursor/rules/kb-enrichment.mdc`
- Domain tech design skill: `.cursor/skills/domain-tech-design/SKILL.md`
- Estimation Sankey spec: [reference.md](reference.md) section "Estimation Sankey HTML (Phase 3b)"
