---
applyTo: "**"
---

Build a complete feature backlog structure from workshop discussions across all domains. Produces a PRD (or updates an existing one), individual epic markdown files, supporting analysis artifacts, and optional workshop prototype seed data - matching the structure used by bankruptcy-management.

**CRITICAL**: Never fabricate content. If information is ambiguous or missing, ask the user.

**CRITICAL**: Never generate work estimates (story points, days, weeks, sprints). Estimation is a human decision.

---

## Pre-Requisites

Read the feature-backlog-builder skill at `.cursor/skills/feature-backlog-builder/SKILL.md` for file structure conventions, artifact templates, and story ID patterns used throughout this command.

---

## Phase 1: Feature Resolution and Discussion Discovery

The user provides a feature name (e.g., "fee-management").

### 1a. Check Existing State

1. Check `requirements/features/{feature}/` for existing PRD and epics
2. Check `requirements/features/{feature}/design/` for PRD files
3. Check `requirements/features/{feature}/epics/` for existing epic files
4. Report what exists and what's missing

### 1b. Cross-Workshop Discussion Discovery

Unlike `/generate-workshop-backlog` (single workshop), this command aggregates discussions from ALL workshops and standalone discussion folders.

**Search workshops.json:**

1. Read `docs/xd-playground/workshops/prototype/src/data/workshops.json`
2. For each workshop's `buckets[].discussions[]`, check if the discussion is relevant to the target feature by scanning:
   - `title` and `keyTopics[]` for feature-related keywords
   - `systemsMentioned[].context` for feature-related references
   - `sourcePath` domain folder name
3. Use broad keyword matching - a fee-management search should match "fee", "late charge", "NSF", "SAP fee", "fee waiver", "fee configuration", "payment posting order" etc.

**Search standalone discussions:**

4. Scan `docs/discussions/` for domain folders related to the feature (e.g., `Fees-Warnings/`, `Cashiering/`)
5. Read summary files from each matching folder

**Build the discussion inventory:**

For each relevant discussion, capture:

```
{
  workshopId,
  workshopName,
  bucketId,
  discussionId,
  title,
  sessionType,
  category: 'prototype' | 'odr' | 'tech' | 'general',
  sourcePath,
  summaryFile,
  implicationsFile,
  keyTopics[],
  relevanceReason (why this discussion relates to the feature)
}
```

### 1c. Approval Gate

Present the discovered inventory grouped by source:

```
Feature: {feature-name}
Existing PRD: Yes/No (path)
Existing Epics: N files

Discussion Sources Found:
  Dedicated ({domain}):
    - [date] {title} ({sessionType}) - {relevanceReason}
  From {workshop-name}:
    - [bucket/discussionId] {title} ({sessionType}) - {relevanceReason}
  From {other-workshop}:
    - ...

Total: N discussions (M ODR, N Tech, O Prototype, P General)
```

Ask: "Are these the right discussions to build the backlog from? Would you like to add or remove any?"

Wait for confirmation before proceeding.

---

## Phase 2: Read Discussion Content

**Use parallel Task agents** (one per domain/workshop source) to read discussions concurrently.

For each discussion in the approved inventory:

1. Read the summary markdown from `docs/discussions/{sourcePath}/{summaryFile}`
2. Read the implications markdown from `docs/discussions/{sourcePath}/{implicationsFile}` (if it exists)
3. Extract:
   - Requirements and business rules
   - Pain points and process gaps
   - User roles mentioned
   - System integrations referenced
   - Open questions raised

Build a context map keyed by `discussionId` with the full content and extracted metadata.

---

## Phase 3: PRD Update

### If PRD exists:

1. Read the existing PRD
2. Diff the discovered discussions against the PRD's listed sources
3. Identify new capabilities, requirements, and business rules from sessions not yet reflected
4. Present the delta: "These N sessions contain content not in the current PRD: ..."
5. Update the PRD with new sections/requirements, preserving existing content
6. Run KB enrichment per `.cursor/rules/kb-enrichment.mdc`

### If no PRD exists:

1. Generate a PRD following `docs/templates/prd-template.md`
2. Source content from the discussion context map
3. Run KB enrichment

### Approval Gate

Present the PRD (or PRD diff) to the user.

Ask: "Does this PRD accurately capture the feature requirements? Would you like to revise anything before I generate epics?"

Wait for confirmation.

---

## Phase 4: Epic Generation

### 4a. Derive Epic Boundaries

Analyze the PRD and discussion context to identify distinct epic boundaries:

- Group related capabilities into epics
- Each epic should represent a coherent, deliverable unit of work
- Consider service ownership boundaries from architecture docs
- Reference how bankruptcy-management structured its epics as a model

Present the proposed epic list:

```
Proposed Epics for {feature}:
  {PREFIX}-EPIC-001: {Epic Name} - {brief scope}
    Sources: {discussionIds}
  {PREFIX}-EPIC-002: {Epic Name} - {brief scope}
    Sources: {discussionIds}
  ...
```

Ask: "Does this epic breakdown look right? Would you like to adjust boundaries or add/remove epics?"

Wait for confirmation.

### 4b. Generate Epic Files (parallel Task agents)

For each approved epic, use parallel Task agents (up to 4 concurrent) to generate a full epic markdown file.

Each agent receives:
- The epic template from `docs/templates/epic-template-v2.md`
- The relevant discussion context (summaries + implications)
- The updated PRD for reference
- Cross-session context from other session types
- The KB enrichment rule from `.cursor/rules/kb-enrichment.mdc`

**Epic file conventions** (from `.cursor/skills/feature-backlog-builder/SKILL.md`):

- **File naming**: `{prefix}-{epic-slug}-epic.md` (e.g., `fm-late-fee-assessment-epic.md`)
- **Epic ID**: `{PREFIX}-EPIC-{NNN}` (e.g., `FM-EPIC-001`)
- **Story IDs**: `[{PREFIX}-{epicNum}-{FE|BE}-{storyNum}]` (e.g., `[FM-001-FE-01]`)
- **Template**: Follow all sections from epic-template-v2.md
- **Stories**: Split into Frontend Stories and Backend Stories sections
- **ACs**: Be specific enough that a junior developer can execute without ambiguity
- **Open Questions**: Include per-epic open questions table

Write each epic to `requirements/features/{feature}/epics/{prefix}-{epic-slug}-epic.md`.

---

## Phase 5: Supporting Artifacts

Generate the root-level analysis files. Reference `.cursor/skills/feature-backlog-builder/reference.md` for detailed format templates.

### 5a. Epic Dependency Map

Create `{prefix}-epic-dependency-map.md` containing:

1. Summary header (Feature name, epic count, story count, SP total)
2. Mermaid dependency graph with sprint wave subgraphs
3. Dependency adjacency table (Epic, Name, SP, Depends On, Depended On By, Depth)
4. Sprint wave sequencing tables with rationale
5. Critical path analysis
6. Risk items affecting sequencing

### 5b. Open Questions Tracker

Create `{prefix}-open-questions-tracker.md` containing:

1. Summary header with counts by status
2. Summary by owner category table
3. Summary by epic table
4. All questions table (ID, Epic, Question, Owner, Category, Status, Resolution)

Aggregate open questions from all generated epic files. Use ID format: `{PREFIX}-EPIC-{NNN}-OQ{N}`.

### 5c. Story Classification Analysis

Create `{prefix}-story-classification-analysis.md` containing:

1. Classification dimensions (Automation Type, Legacy/New, Priority)
2. Per-epic story classification tables
3. Aggregate statistics

Use the classification definitions from `.cursor/skills/requirement-arch-analysis/reference.md`.

---

## Phase 6: Approval Gate

Present a complete summary:

```
Feature Backlog: {feature-name}

Files to write:
  requirements/features/{feature}/
    design/
      PRD - {Feature Name}.md (updated/created)
    epics/
      {prefix}-{epic-1}-epic.md
      {prefix}-{epic-2}-epic.md
      ...
    {prefix}-epic-dependency-map.md
    {prefix}-open-questions-tracker.md
    {prefix}-story-classification-analysis.md

Totals:
  Epics: N
  Stories: N (FE: X, BE: Y)
  Acceptance Criteria: N
  Open Questions: N

Discussion Coverage:
  Referenced: N/{total} discussions
  Unreferenced: {list any gaps}
```

Ask: "Does this backlog structure look correct? Shall I write the files?"

- If approved, proceed to Phase 7
- If changes requested, iterate on the relevant files
- If aborted, stop

---

## Phase 7: Write Files

1. Create directory structure: `requirements/features/{feature}/epics/` (if needed)
2. Write/update the PRD to `requirements/features/{feature}/design/`
3. Write all epic files to `requirements/features/{feature}/epics/`
4. Write analysis artifacts to the feature root

---

## Phase 8: Workshop Prototype Seed Generation

Generate a seed JSON file so the backlog is viewable in the workshop prototype and can be pushed to DynamoDB.

Unlike `/generate-workshop-backlog` (which is scoped to a single workshop), this command produces a **feature-scoped seed** that aggregates stories from cross-workshop discussions into a single backlog structure.

### 8a. Generate Seed JSON

Read the seed schema from `/generate-workshop-backlog` Phase 3. Map the markdown epics/stories into the JSON structure:

1. Read all epic files from `requirements/features/{feature}/epics/`
2. For each epic, extract stories with their ACs, priorities, and discussion sources
3. Group epics under features (derive feature groupings from epic themes - the PRD's capability areas)
4. Map fields per the skill reference (`/.cursor/skills/feature-backlog-builder/reference.md` "Seed JSON Mapping")

**Key mapping rules:**
- Story description ("As a...") → `stories[].businessValue`
- Story ACs → `stories[].acceptanceCriteria[]` with `given/when/then` fields
- Story priority → `stories[].priority`
- Epic source discussion paths → `sourceDiscussionIds[]` (use `{bucketId}/{discussionId}` format for workshop discussions, or the standalone discussion folder path for pre-workshop sessions)
- `systemIntegrations`: populated from the epic's Integration Points section

**Feature-scoped seed ID**: Use `{feature-slug}` as the seed identifier (e.g., `fee-management`), not a workshop ID. This distinguishes feature-scoped seeds from workshop-scoped seeds.

5. Write assembled seed to `api/xd-backlog/data/backlog-seeds/{feature-slug}.json`
6. Write per-feature partials to `api/xd-backlog/data/backlog-seeds/partials/{feature-slug}/` for iterative editing

### 8b. Seed to DynamoDB

Ask: "Seed file written. Would you like to push it to DynamoDB now?"

If yes, run from the **workspace root**:

```bash
npm run backlog:seed -- {feature-slug}
```

If the command fails:
- Check if `aws sso login` is needed (run `npm run aws:sso`)
- Check if the API is deployed
- Surface the error and suggest remediation

If no, note that the seed file is ready for manual seeding later:

```
To seed later: npm run backlog:seed -- {feature-slug}
```

### 8c. Verify

After successful seeding:
- Confirm item counts match: features, epics, stories, ACs
- Note the seed file path for future re-seeding

---

## Phase 9: Completion Summary

```
Feature backlog created for {feature-name}.

Markdown artifacts:
  requirements/features/{feature}/
    design/PRD - {Feature Name}.md (updated)
    epics/ ({N} epic files)
    {prefix}-epic-dependency-map.md
    {prefix}-open-questions-tracker.md
    {prefix}-story-classification-analysis.md

Prototype seed:
  api/xd-backlog/data/backlog-seeds/{feature-slug}.json
  DynamoDB: {seeded | not seeded - run `npm run backlog:seed -- {feature-slug}`}

Totals:
  Epics: {N} | Stories: {N} (FE: {X}, BE: {Y}) | ACs: {N} | Open Questions: {N}

Next steps:
  1. Create a PR with these files for review
  2. Schedule architecture walkthrough with technical partner
  3. To sync epics to Jira: use /create-jira-ticket
  4. To run estimation analysis: use the requirement-arch-analysis skill
  5. To re-seed later: npm run backlog:seed -- {feature-slug}

Unresolved items:
  - {N} open questions requiring stakeholder input
  - {list any unreferenced discussions or coverage gaps}
```

---

## Do NOT

- Create Jira tickets (use `/create-jira-ticket`)
- Modify `workshops.json` (use `/process-transcript` to add sessions)
- Deploy infrastructure
- Generate work estimates (time, sprints, velocity)
- Invent discussion content not present in the source files
- Skip approval gates
