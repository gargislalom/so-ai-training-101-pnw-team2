---
applyTo: "**"
---

# Process User Prototype Review Session

Processes a User Prototype Review session where users react to the prototype and provide direct actionable feedback on what they want changed. Generates requirement update proposals for PRDs, creates/updates epics directly, and validates all assumptions. Does NOT modify prototypes (XD team owns prototype updates) or directly modify PRDs.

The goal is to capture user feedback and translate it into requirements for the future state application that will replace the legacy system.

## Input

**Primary (one of):**
- A transcript file (`.vtt`, `.docx`, `.txt`) from the prototype review session
- Pasted notes or bullet points summarizing user feedback
- A reference to a specific domain (Bankruptcy, Collections, Foreclosure, Loss Mitigation, REO, Warnings)

**Optional - Observer Notes:**
- One or more files (`.md`, `.txt`, `.docx`) containing notes taken by meeting observers
- Observer notes capture context the transcript misses: body language cues, sidebar conversations, whiteboard sketches, priority signals, and real-time interpretations of user reactions
- When provided, observer notes are cross-referenced against the transcript during atomic extraction

## Multi-Agent Workflow

### Phase 1: Context Discovery (parallel agents)

**Agent 1 - Requirements Discovery** (`explore`):
Scan `requirements/features/` for the identified domain. Collect:
- All PRDs (`design/PRD - *.md` and `*-prd.md`)
- All epics (`epics/*.md`)
- Workshop summaries (`eureka-workshop-requirements-summary.md`)
- Architecture docs (`*-architecture.md`)
- Clarifications and open questions (`*-clarifications.md`, `*-open-questions.md`)

Return structured inventory with file paths and brief summary of each document's scope and status.

**Agent 2 - Design Context** (`explore`):
Scan `docs/xd-playground/` for the identified domain. Collect:
- OOUX analysis (`*-ooux-analysis.md`)
- Product documentation (`*-product-documentation.md`)
- User flows (`*-user-flows.md`)
- Wireframe specs (`*-wireframes.md`)
- Prototype scope and discussion guides (`SCOPE.md`, `DISCUSSION_GUIDE.md`)

Return structured summary of current design intent, entity model, and user workflows.

**Agent 3 - KB Enrichment** (`shell`):
For each open question or ambiguity in the user feedback, query the knowledge base:

```bash
aws bedrock-agent-runtime retrieve \
  --profile local-development \
  --knowledge-base-id JOVETQBNBE \
  --retrieval-query text="[contextual query from feedback]" \
  --retrieval-configuration 'vectorSearchConfiguration={numberOfResults=5}' \
  --query 'retrievalResults[].content.text' \
  --output text
```

Use `required_permissions: ["all"]` for network access. Evaluate results for relevance per KB enrichment rules. Return relevant context with source attribution, flag gaps where KB returned insufficient context.

**Troubleshooting - Expired AWS Token**: If the query fails with an expired token or credentials error, ensure the command is using `--profile local-development`. If it still fails, run `aws sso login --profile local-development` and alert the user to complete the SSO sign-in from their browser before retrying.

### Phase 2: Feedback Extraction & Classification

#### Step 1 - Atomic Extraction (MANDATORY)

Perform exhaustive line-by-line extraction of every distinct request from the transcript. Walk through each timestamp block sequentially.

**If observer notes are provided:** After transcript extraction, scan observer notes for uncaptured items. Add these tagged with `(Source: Observer Notes)`. Where observer notes add context to an existing item, append that context.

**Decomposition rules:**
- If a single utterance contains multiple distinct requests, each becomes its own item. "A and B" where A and B can be independently implemented = two items.
- Separate **visual/UI changes** from **functional/behavioral requirements** even from the same utterance.
- Separate **data display changes** from **data model changes**. "Show X on screen" (display) vs "track X in the system" (model) may be one or two items.
- When a speaker lists multiple widgets, fields, metrics, or components, each is a separate item unless explicitly described as a single composite element.

**Output:** Numbered list of atomic feedback items with: item number, speaker name + timestamp range, specific request (one sentence), direct quote.

#### Step 2 - Extraction Verification (MANDATORY)

Re-scan transcript beginning to end and verify:
- Every timestamp block contributed at least one item (or was facilitator-only)
- No compound utterances left un-split
- Total item count is plausible for transcript length (~2-4 items per minute of substantive discussion)

Add missed items before proceeding.

#### Step 3 - Feedback Classification

Categorize each atomic item. Apply the **first matching** category:
- **Contradiction** - Explicitly conflicts with a documented requirement, policy, or prior decision. Must cite conflicting source.
- **Requirement Change** - Modifies an existing specific requirement (reference REQ-ID or document section)
- **New Requirement** - Introduces a capability, workflow, data element, or behavior not present in any existing document. Default when no existing doc covers the request.
- **Clarification** - Resolves a specific documented open question. MUST reference the question by ID or exact text. If none matches, use New Requirement or Enhancement.
- **Enhancement** - Extends an existing capability with additional detail without changing its fundamental scope
- **Out of Scope** - Explicitly deferred by facilitator or participants

#### Step 4 - Impact Matrix
For each classified item, determine:
- Which PRDs are affected (by file path)
- Which epics are affected (by file path)
- Whether new epics need to be created
- Data contract impact (per mandatory assessment rules)

### Phase 3: Risk & Consistency Analysis (parallel agents)

**Agent 4 - Risk Documentation** (`generalPurpose`):
Review feedback against existing requirements and identify:
- **Scope risks**: Feedback significantly expanding scope beyond current PRD boundaries
- **Dependency risks**: Feedback creating new cross-feature dependencies
- **Technical risks**: Feedback potentially conflicting with architectural constraints
- **Timeline risks**: Feedback requiring prerequisite work not yet planned
- **Data risks**: Changes affecting data contracts consumed by Data Engineering

Format as risk register with severity (High/Medium/Low), description, affected documents, recommended mitigation.

**Agent 5 - Inconsistency Detection** (`generalPurpose`):
Cross-reference user feedback against ALL existing documents from Phase 1. Flag:
- Contradictions between feedback and existing PRDs
- Contradictions between feedback and existing prototype behavior
- Contradictions between feedback and prior workshop summaries
- Inconsistencies within the feedback itself (conflicting requests)
- Gaps where feedback references entities or workflows not documented

Format each with: feedback item, conflicting document (file path + section), nature of conflict, recommended resolution.

### Phase 4: Requirements Update (sequential, with approval)

**Present the following to the user for approval before making changes:**

1. **Summary of proposed changes** - Grouped by document
2. **Risk register** - From Agent 4
3. **Inconsistencies found** - From Agent 5
4. **New artifacts needed** - New epics to create
5. **Dependencies identified** - Cross-feature and cross-team

**After user approval, execute updates:**

#### PRDs - Generate Requirement Update Proposal (do NOT modify PRDs directly)

Create a proposal document at `docs/discussions/Workshop/{date}/Proposals/{date}_{domain}_User-Prototype-Review_PRD-Update-Proposal.md`:

```markdown
# Requirement Update Proposal - [Domain]

## Proposal Metadata

| Field | Value |
|-------|-------|
| **Session Type** | User Prototype Review |
| **Session Date** | [date] |
| **Domain** | [domain] |
| **Target PRD** | [PRD filename and path] |
| **Total Proposed Changes** | [count] |
| **Generated By** | AI-assisted extraction from session transcript |

## Proposed Changes

### [N]. [Change Title]
- **PRD Section**: [Section number and name]
- **Change Type**: New Requirement | Requirement Modification | Scope Change | Dependency Addition
- **Current State**: [What the PRD currently says, or "N/A - new addition"]
- **Proposed Update**: [Exact text or structured content to add/replace]
- **Source**: [Feedback item number, speaker, timestamp]
- **Rationale**: [Why this change is warranted]

## Deferred Items
[Items noted but not proposed for the PRD, with rationale]

## Assumptions
[Cross-reference to Assumption Register for assumptions underlying these proposals]
```

#### Epics - Update Directly

For **existing epics**:
- Update technical context and scope
- Add new stories to the Stories Breakdown section
- Update dependencies and integration points
- Update open questions
- Add `<!-- Workshop Update: [date] - User Prototype Review -->` annotations

For **new epics** (if needed):
- Use template from `docs/templates/epic-template-v2.md`
- Place in `requirements/features/{domain}/epics/`
- Reference architecture conventions from `docs/architecture/conventions/`
- Confirm with user before creation

### Phase 5: Assumption Identification & Validation (MANDATORY)

After all requirement updates and proposals are generated, perform a dedicated assumption audit.

#### Step 1 - Assumption Extraction

Review every requirement generated or updated in this session and extract all assumptions (explicit and implicit):
- **Behavioral assumptions** - Assumed user behavior or workflow patterns not directly stated by participants
- **Data assumptions** - Assumed data availability, format, or source
- **System assumptions** - Assumed system capabilities, integrations, or constraints
- **Business rule assumptions** - Assumed policies, thresholds, or business logic
- **Scope assumptions** - Assumed boundaries of what is/isn't included

#### Step 2 - Assumption Validation

For each assumption, attempt validation in this order:
1. Check existing PRDs, epics, and architecture docs for confirmation
2. Query KB for supporting or contradicting context
3. Cross-reference against other workshop session outputs

Classify each assumption as:
- **Confirmed** - Validated against existing documentation or KB (cite source)
- **Needs Stakeholder Validation** - Requires confirmation from business/user participants
- **Needs Technical Validation** - Requires confirmation from technical team
- **Unresolvable from Available Context** - No existing source addresses this; flag for follow-up

#### Step 3 - Assumption Register

Create a structured register:

| # | Assumption | Source Requirement | Category | Validation Status | Risk if Wrong | Recommended Action |
|---|-----------|-------------------|----------|-------------------|--------------|-------------------|
| 1 | [What was assumed] | [Requirement/epic reference] | [Category] | [Status] | [Impact description] | [How to validate] |

#### Step 4 - User Presentation

Present the assumption register and flag any high-risk unvalidated assumptions that could significantly affect requirement accuracy. Recommend which assumptions should be validated before the next session.

### Phase 6: Output Documents

#### Workshop Feedback Summary
Save to `docs/discussions/Workshop/{date}/Summary/{date}_{domain}_User-Prototype-Review_Summary.md`:
- Session metadata (date, domain, participants if known)
- Categorized feedback items
- Decisions made during review
- Open questions requiring follow-up

#### Requirement Update Proposal
Save to `docs/discussions/Workshop/{date}/Proposals/{date}_{domain}_User-Prototype-Review_PRD-Update-Proposal.md` (generated in Phase 4)

#### Assumption Register
Save to `docs/discussions/Workshop/{date}/{date}_{domain}_Assumption-Register.md`

#### Change Log
Append to or create `docs/discussions/Workshop/{date}/{date}_{domain}_Change-Log.md`:
- Table of all documents modified with before/after summaries
- New documents created
- Deferred items with rationale

#### Risk & Dependency Report
Save to `docs/discussions/Workshop/{date}/{date}_{domain}_Risks-Dependencies.md`:
- Risk register
- Dependency map
- Inconsistencies found and resolutions applied

### Phase 7: Jira (optional)

After local updates are complete, offer to:
- Create new epics in Jira (SPM project) for work identified
- Create stories under new or existing epics

Follow Jira creation rules from `create-jira-ticket.md`. Confirm with user before creating external artifacts.

**CRITICAL**: Never generate work estimates (story points, days, weeks, sprints).

## Data Contract Impact Assessment (MANDATORY)

For every session processed, assess whether changes impact data contracts consumed by the Data Engineering team. Include the Data Contract Impact section in all new epics. Reference impact in the Requirement Update Proposal where applicable.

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
- **Source attribution**: Tag all changes with workshop date and "User Prototype Review" session type
- **Preserve existing content**: Append and annotate, never silently remove existing requirements
- **KB-first**: Query knowledge base before escalating ambiguities to the user
- **Validate assumptions**: Every session MUST produce an assumption register
