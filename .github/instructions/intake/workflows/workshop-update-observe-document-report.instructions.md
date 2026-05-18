---
applyTo: "**"
---

# Process Observe, Document, Report (ODR) Session

Processes an ODR session where an individual user is observed using the existing legacy system, walking through their day-to-day workflow. The session is recorded and transcribed. This command extracts current-state workflows, pain points, workarounds, and business rules from the observation, then translates them into future state requirements for the replacement application.

Generates requirement update proposals for PRDs, creates/updates epics directly, and validates all assumptions. Does NOT modify prototypes (XD team owns prototype updates) or directly modify PRDs.

## Input

**Primary (one of):**
- A transcript file (`.vtt`, `.docx`, `.txt`) from the ODR session recording
- Pasted notes or bullet points from the observation
- A reference to a specific domain (Bankruptcy, Collections, Foreclosure, Loss Mitigation, REO, Warnings)

**Optional - Observer Notes:**
- One or more files (`.md`, `.txt`, `.docx`) containing notes taken by the observer(s) during the session
- Observer notes are critical for ODR sessions because they capture what the user did on screen, the sequence of clicks and navigation paths, moments of hesitation or frustration, and workarounds that users may not verbally explain
- When provided, observer notes are the primary source of workflow extraction alongside the transcript

## Multi-Agent Workflow

### Phase 1: Context Discovery (parallel agents)

**Agent 1 - Requirements Discovery** (`explore`):
Scan `requirements/features/` for the identified domain. Collect:
- All PRDs (`design/PRD - *.md` and `*-prd.md`)
- All epics (`epics/*.md`)
- Workshop summaries (`eureka-workshop-requirements-summary.md`)
- Architecture docs (`*-architecture.md`)
- Clarifications and open questions (`*-clarifications.md`, `*-open-questions.md`)

Return structured inventory with file paths and brief summary of each document's scope and status. Flag any existing requirements that describe legacy system behavior - these are key cross-reference points.

**Agent 2 - Design Context** (`explore`):
Scan `docs/xd-playground/` for the identified domain. Collect:
- OOUX analysis (`*-ooux-analysis.md`)
- Product documentation (`*-product-documentation.md`)
- User flows (`*-user-flows.md`)
- Wireframe specs (`*-wireframes.md`)
- Prototype scope (`SCOPE.md`)

Return structured summary of current design intent, entity model, and planned user workflows. These represent the future state vision to compare against observed legacy workflows.

**Agent 3 - KB Enrichment** (`shell`):
For each workflow step, business rule, or system behavior observed, query the knowledge base for existing documentation:

```bash
aws bedrock-agent-runtime retrieve \
  --profile local-development \
  --knowledge-base-id JOVETQBNBE \
  --retrieval-query text="[contextual query about observed workflow or behavior]" \
  --retrieval-configuration 'vectorSearchConfiguration={numberOfResults=5}' \
  --query 'retrievalResults[].content.text' \
  --output text
```

Use `required_permissions: ["all"]` for network access. Focus queries on:
- Legacy system workflows already documented
- Business rules that may explain observed behavior
- Prior discussions about replacing specific legacy processes

Return relevant context with source attribution, flag gaps where KB returned insufficient context.

**Troubleshooting - Expired AWS Token**: If the query fails with an expired token or credentials error, ensure the command is using `--profile local-development`. If it still fails, run `aws sso login --profile local-development` and alert the user to complete the SSO sign-in from their browser before retrying.

### Phase 2: Observation Extraction & Analysis

#### Step 1 - Workflow Extraction (MANDATORY)

Walk through the transcript and observer notes chronologically to reconstruct the complete workflow the user performed. For each distinct activity:

**Capture:**
- The task or goal the user was trying to accomplish
- The sequence of steps taken (screens visited, fields populated, buttons clicked)
- Any verbal commentary explaining why they do it this way
- Moments of hesitation, confusion, or expressed frustration
- Workarounds or manual steps that compensate for system limitations
- Data lookups from external sources (spreadsheets, other systems, paper)
- Handoffs to other people or systems
- Suggested solutions and note as user identified solution

**Decomposition rules:**
- Each distinct task or sub-workflow becomes its own item, even if the user performs them in a continuous flow
- Separate the **workflow step** from the **pain point** expressed about that step - these are two items
- Separate **data entry** from **data lookup** even when they happen together ("I check this spreadsheet to get the value, then type it in here" = two items)
- When users describe multiple workarounds, each is a separate item
- When users reference multiple systems or screens, each transition is a navigation touchpoint worth capturing

**Output:** Numbered list of observation items with: item number, timestamp range, observation type (see Step 3 categories), description, direct quote or observer note.

#### Step 2 - Extraction Verification (MANDATORY)

Re-scan transcript and observer notes beginning to end and verify:
- The reconstructed workflow is complete and sequential
- No activities or screen transitions were skipped
- Pain points and workarounds are captured separately from the steps they relate to
- All verbal commentary about "why" has been extracted

Add missed items before proceeding.

#### Step 3 - Observation Classification

Categorize each item. Apply the **first matching** category:
- **Current Workflow Step** - A step in how the user currently accomplishes a task in the legacy system
- **Pain Point** - An expressed frustration, inefficiency, or source of errors in the current process
- **Workaround** - A manual or ad-hoc process the user employs to compensate for system limitations
- **Business Rule (Observed)** - A rule or policy the user follows that may not be documented elsewhere, evidenced by their actions
- **Data Usage Pattern** - How the user accesses, transforms, or cross-references data across systems
- **Integration Touchpoint** - Points where the user moves between systems, copies data, or relies on external tools
- **Undocumented Procedure** - A process the user follows that appears nowhere in existing requirements or documentation

#### Step 4 - Future State Requirement Derivation

For each observation item, determine the future state implication:
- **Current Workflow Step** → Does the future state application need to support this? How should it work differently?
- **Pain Point** → What requirement would eliminate this pain point?
- **Workaround** → What system capability would make this workaround unnecessary?
- **Business Rule** → Does this rule need to be codified in the future state system?
- **Data Usage Pattern** → What data access or integration does the future state need to provide?
- **Integration Touchpoint** → Should the future state consolidate this, or does the integration need to be preserved?
- **Undocumented Procedure** → Should this become a documented requirement?

Map each derived requirement to:
- Which PRDs are affected (by file path)
- Which epics are affected (by file path)
- Whether new epics need to be created
- Whether this is a net-new requirement or validates/modifies an existing one

### Phase 3: Risk & Consistency Analysis (parallel agents)

**Agent 4 - Gap Analysis** (`generalPurpose`):
Compare observed workflows against existing future state requirements and identify:
- **Coverage gaps**: Observed workflows with no corresponding future state requirement
- **Scope risks**: Observed workflows suggesting the future state scope needs expansion
- **Assumption risks**: Existing requirements that assume a workflow different from what was observed
- **Dependency risks**: Observed integrations that create dependencies for the future state
- **Data risks**: Observed data patterns that affect data contracts or Data Engineering consumption

Format as a gap register with severity (High/Medium/Low), description, affected documents, and recommended action.

**Agent 5 - Consistency Validation** (`generalPurpose`):
Cross-reference observations against ALL existing documents from Phase 1. Flag:
- Observations that contradict existing PRD requirements (legacy reality vs. documented future state)
- Observations that contradict existing OOUX entity models
- Observations that validate or invalidate prior workshop feedback
- Observations that reveal workflows not covered by any existing prototype
- Discrepancies between what users said in prototype reviews vs. what they actually do in the legacy system

Format each with: observation item, relevant document (file path + section), nature of the finding, recommended action.

### Phase 4: Requirements Update (sequential, with approval)

**Present the following to the user for approval before making changes:**

1. **Observed workflow summary** - Complete workflow reconstruction
2. **Derived requirements** - Grouped by new vs. modification to existing
3. **Gap register** - From Agent 4
4. **Consistency findings** - From Agent 5
5. **New artifacts needed** - New epics to create
6. **Dependencies identified** - Cross-feature and cross-team

**After user approval, execute updates:**

#### PRDs - Generate Requirement Update Proposal (do NOT modify PRDs directly)

Create a proposal document at `docs/discussions/Workshop/{date}/Proposals/{date}_{domain}_ODR_PRD-Update-Proposal.md`:

```markdown
# Requirement Update Proposal - [Domain] (ODR Session)

## Proposal Metadata

| Field | Value |
|-------|-------|
| **Session Type** | Observe, Document, Report |
| **Session Date** | [date] |
| **Domain** | [domain] |
| **Observed User Role** | [role/title if known] |
| **Target PRD** | [PRD filename and path] |
| **Total Proposed Changes** | [count] |
| **Generated By** | AI-assisted extraction from ODR session |

## Observed Workflow Summary
[Brief reconstruction of the workflow observed, for PRD reviewer context]

## Proposed Changes

### [N]. [Change Title]
- **PRD Section**: [Section number and name]
- **Change Type**: New Requirement | Requirement Modification | Gap Fill | Business Rule Addition
- **Current State**: [What the PRD currently says, or "N/A - gap identified"]
- **Proposed Update**: [Exact text or structured content to add/replace]
- **Observation Source**: [Observation item number, timestamp, classification]
- **Legacy Behavior**: [What the user currently does and why]
- **Future State Rationale**: [Why the future state should address this]

## Deferred Items
[Items noted but not proposed, with rationale]

## Assumptions
[Cross-reference to Assumption Register]
```

#### Epics - Update Directly

For **existing epics**:
- Update technical context with observed legacy system behavior
- Add new stories derived from observations
- Update dependencies and integration points
- Add observed business rules to acceptance criteria where applicable
- Update open questions with discoveries from the session
- Add `<!-- Workshop Update: [date] - ODR Session -->` annotations

For **new epics** (if needed):
- Use template from `docs/templates/epic-template-v2.md`
- Place in `requirements/features/{domain}/epics/`
- Reference architecture conventions from `docs/architecture/conventions/`
- Confirm with user before creation

### Phase 5: Assumption Identification & Validation (MANDATORY)

After all requirement updates and proposals are generated, perform a dedicated assumption audit.

ODR sessions are particularly prone to assumptions because the observer interprets user behavior. Pay special attention to:

#### Step 1 - Assumption Extraction

Review every derived requirement and extract all assumptions:
- **Behavioral assumptions** - Interpreting why the user performed a step in a particular way
- **Universality assumptions** - Assuming the observed workflow applies to all users in this role, not just this individual
- **Frequency assumptions** - Assuming how often a workflow is performed based on a single observation
- **Data assumptions** - Assuming data availability, format, or source in the future state based on legacy observation
- **System assumptions** - Assuming the legacy system behavior observed represents intended behavior vs. a bug or limitation
- **Business rule assumptions** - Interpreting an observed pattern as a business rule when it may be personal preference

#### Step 2 - Assumption Validation

For each assumption, attempt validation in this order:
1. Check existing PRDs, epics, and architecture docs for confirmation
2. Query KB for supporting or contradicting context
3. Cross-reference against other workshop session outputs (prototype reviews may confirm or contradict)

Classify each assumption as:
- **Confirmed** - Validated against existing documentation or KB (cite source)
- **Needs Stakeholder Validation** - Requires confirmation from business/user participants
- **Needs Additional Observation** - Single observation insufficient; needs more ODR sessions
- **Needs Technical Validation** - Requires confirmation from technical team
- **Unresolvable from Available Context** - No existing source addresses this; flag for follow-up

#### Step 3 - Assumption Register

Create a structured register:

| # | Assumption | Source Observation | Category | Validation Status | Risk if Wrong | Recommended Action |
|---|-----------|-------------------|----------|-------------------|--------------|-------------------|
| 1 | [What was assumed] | [Observation item reference] | [Category] | [Status] | [Impact description] | [How to validate] |

#### Step 4 - User Presentation

Present the assumption register and flag any high-risk unvalidated assumptions. For ODR sessions, specifically highlight:
- Assumptions about workflow universality (single user observation vs. standard practice)
- Assumptions about business rules derived from observed behavior
- Gaps between observed legacy behavior and documented future state requirements

### Phase 6: Output Documents

#### ODR Session Summary
Save to `docs/discussions/Workshop/{date}/Summary/{date}_{domain}_ODR_Summary.md`:
- Session metadata (date, domain, observed user role, duration if known)
- Reconstructed workflow with step-by-step narrative
- Pain points and workarounds identified
- Business rules observed
- Integration touchpoints documented
- Open questions requiring follow-up

#### Requirement Update Proposal
Save to `docs/discussions/Workshop/{date}/Proposals/{date}_{domain}_ODR_PRD-Update-Proposal.md` (generated in Phase 4)

#### Assumption Register
Save to `docs/discussions/Workshop/{date}/{date}_{domain}_Assumption-Register.md` (append if file exists from another session the same day)

#### Change Log
Append to or create `docs/discussions/Workshop/{date}/{date}_{domain}_Change-Log.md`:
- Table of all documents modified with before/after summaries
- New documents created
- Deferred items with rationale

#### Gap & Dependency Report
Save to `docs/discussions/Workshop/{date}/{date}_{domain}_Risks-Dependencies.md`:
- Coverage gap register
- Dependency map
- Consistency findings and resolutions applied

### Phase 7: Jira (optional)

After local updates are complete, offer to:
- Create new epics in Jira (SPM project) for work identified
- Create stories under new or existing epics

Follow Jira creation rules from `create-jira-ticket.md`. Confirm with user before creating external artifacts.

**CRITICAL**: Never generate work estimates (story points, days, weeks, sprints).

## Data Contract Impact Assessment (MANDATORY)

For every session processed, assess whether derived requirements impact data contracts consumed by the Data Engineering team. ODR sessions frequently reveal data patterns not previously documented. Include Data Contract Impact section in all new epics. Reference impact in the Requirement Update Proposal where applicable.

## KB Enrichment Log (MANDATORY)

Every output document MUST include a KB Enrichment Log section per the `kb-enrichment.mdc` rule.

## Domain-to-Folder Mapping

| Domain | Requirements Path | Design Context Path |
|--------|------------------|---------------------|
| Bankruptcy | `requirements/features/bankruptcy-management/` | `docs/xd-playground/bankruptcy/` |
| Collections | `requirements/features/` (no dedicated folder yet) | `docs/xd-playground/Collections/` |
| Foreclosure | `requirements/features/foreclosure-management/` | `docs/xd-playground/Foreclosure/` |
| Loss Mitigation | `requirements/features/loss-mitigation-management/` | `docs/xd-playground/Loss-Mitigation/` |
| REO | `requirements/features/reo-management/` | `docs/xd-playground/REO/` |
| Warnings | `requirements/features/warning-management/` | `docs/xd-playground/warnings/` |

## Mandatory Rules

- **NO ESTIMATES**: Never generate story points, days, weeks, or sprint assignments
- **NO DIRECT PRD EDITS**: Generate Requirement Update Proposals; PRDs are updated separately
- **Confirm before modifying**: Show user a preview of all proposed changes before writing
- **Source attribution**: Tag all changes with workshop date and "ODR Session" type
- **Preserve existing content**: Append and annotate, never silently remove existing requirements
- **KB-first**: Query knowledge base before escalating ambiguities to the user
- **Validate assumptions**: Every session MUST produce an assumption register
- **Single-observation caution**: Flag when a requirement is derived from observing a single user; recommend additional observation to confirm universality
