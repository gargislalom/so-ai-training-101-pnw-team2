---
applyTo: "**"
---

Generate an Epic document from an approved PRD, automatically referencing relevant architectural conventions, and create corresponding JIRA Epic and Confluence page artifacts. This command is owned by the intake team and runs AFTER a PRD has been approved and merged.

**CRITICAL**: Never fabricate content. If information is ambiguous or missing, ask the user.

**CRITICAL**: Never generate work estimates (story points, days, weeks, sprints). Estimation is a human decision.

---

## Step 1: PRD and Epic Identification

Ask the user:
1. **Parent PRD** - Which approved PRD does this Epic belong to? Point to the file in `requirements/features/`
2. **Epic name** - What is this Epic called? (e.g., "Packet Review Hub", "Escrow Analysis Engine")
3. **Epic scope** - Which PRD requirements/capabilities does this Epic address? (reference PRD section numbers)

Then:
1. Read the parent PRD
2. Check `requirements/features/{feature}/epics/` for existing Epics under this feature
3. If this is an update to an existing Epic, present it and confirm with the user

---

## Step 2: Knowledge Base Enrichment

Query the KB for architectural and domain context relevant to this Epic. Run multiple targeted queries scoped to what the Epic document actually needs.

```bash
aws bedrock-agent-runtime retrieve \
  --knowledge-base-id JOVETQBNBE \
  --retrieval-query text="[query]" \
  --retrieval-configuration 'vectorSearchConfiguration={numberOfResults=5}' \
  --query 'retrievalResults[].content.text' \
  --output text
```

Use `required_permissions: ["all"]` to enable network access.

**If you get a token expiration error**, run `aws sso login` (with `required_permissions: ["all"]`) and retry the query.

**Run these queries (substitute the actual epic/feature name):**

1. **Architecture & service design**: `"How is [feature/epic domain] implemented architecturally? What services and components are involved?"`
2. **Data model & schema**: `"[feature/epic domain] data model database schema DynamoDB table structure"`
3. **Domain events & integration**: `"What domain events does [feature/epic domain] publish or consume? What are the integration points?"`
4. **Related epics & prior implementation**: `"Epic implementation for [feature/epic domain] or [related capability] technical specifications"`
5. **Business rules for acceptance criteria**: `"[feature/epic domain] business rules validation edge cases error handling"`

**Adapting queries:**
- Derive query terms from the parent PRD's scope and requirements sections
- If the Epic involves UI, add: `"[feature] user interface components frontend patterns"`
- If the Epic involves APIs, add: `"[feature] API endpoints request response contract"`
- Run follow-up queries when initial results reveal related systems

Evaluate results per `.cursor/rules/kb-enrichment.mdc`. Discard noise. Log every query and its relevance in the KB Enrichment Log.

---

## Step 3: Architectural Convention Auto-Reference

Scan `docs/architecture/conventions/` for relevant conventions. Apply these rules:

| Convention | When to Reference |
|-----------|-------------------|
| **Logging** | Almost always - unless there's no code component |
| **Event-Driven Messaging** | Any work involving domain events or async communication |
| **Context Objects** | Any work with APIs (creating/calling), DynamoDB (read/write), or domain events |
| **Testing** | Always - required for all code creation or changes |

Reference conventions by name in the Epic document. Do NOT copy convention content into the Epic. Direct implementers to review the conventions in `docs/architecture/conventions/`.

---

## Step 4: Generate Epic Document

Load the Epic template from `docs/templates/epic-template.md` and generate the Epic.

**Content sources (in priority order):**
1. Parent PRD (primary source of requirements and scope)
2. KB-retrieved architectural context (with source attribution)
3. Architectural conventions (auto-referenced)
4. Related discussion summaries and decision records

**For each section of the template:**
- Fill in from PRD and KB context
- Mark sections with `[TBD - requires input]` when genuinely unavailable
- Include C3-level component diagrams where possible (using mermaid)
- Include service interaction sequence diagrams where applicable

**Mandatory sections:**
- **Data Contract Impact** (Section 3) - Assess per the template. If no impact, explicitly state it.
- **Architecture Conventions Referenced** - List all conventions that apply to this Epic with brief rationale

**Epic optimization for LLM consumption:**
This Epic will be consumed by AE Feature Pods working with AI tools. Structure requirements clearly with:
- Explicit acceptance criteria
- Specific field names, data types, and validation rules
- Clear integration points and dependencies
- Referenced architectural patterns

---

## Step 5: Approval Gate

**STOP and present the complete Epic document to the user.**

Display:
1. The full Epic document
2. List of architectural conventions auto-referenced
3. Data contract impact assessment
4. Any areas marked `[TBD]` that need input

Ask: "Does this Epic accurately capture the technical requirements? Would you like to revise anything before I write it?"

- If approved, proceed to Step 6
- If revisions requested, incorporate and re-present

---

## Step 6: Write Epic Document

Once approved:
1. Create `requirements/features/{feature}/epics/` directory if needed
2. Write the Epic to `requirements/features/{feature}/epics/{Epic Name}.md`

---

## Step 7: JIRA and Confluence Artifact Creation

**Present a preview before creating anything.** Show the user exactly what will be created.

### JIRA Epic

```
Project: <PROJECT_KEY>
Type: Epic
Summary: [Epic Name]
Description: [2-3 sentence summary with links to Confluence and GitHub]
Labels: [feature-slug, relevant-labels]
Custom Fields:
  - Feature Flag (customfield_10310): {"value": "None"}
  - Req Source (customfield_10343): {"value": "Intake Process"}
```

**Cloud ID**: `b2337559-d66e-4f18-9f0f-be409d56ac32`
**Project Key**: <PROJECT_KEY>

Ask: "Shall I create this JIRA Epic? [Yes / No / Modify]"

### Confluence Page

Create under the parent feature's Confluence page (not directly under Big Live PRDs).

1. Find the feature's Confluence page: `mcp_atlassian_searchConfluenceUsingCql: title ~ "{Feature Name}" AND space = <CONFLUENCE_SPACE>`
2. Create Epic page as child of the feature page
3. Body: The Epic document content in markdown (MCP converts to Confluence format)

Ask: "Shall I create this Confluence page under the {Feature Name} feature? [Yes / No / Modify]"

### Link Everything

After creating artifacts:
1. Update the local Epic document header with JIRA Epic key and Confluence page URL
2. Add GitHub link in Confluence page:
   ```
   https://github.com/<GITHUB_ORG>/intake/blob/main/requirements/features/{feature}/epics/{Epic Name}.md
   ```

---

## Step 8: Next Steps Guidance

After writing:

> **Epic created.** Artifacts:
> - Local: `requirements/features/{feature}/epics/{Epic Name}.md`
> - JIRA: [<PROJECT_KEY>-XXXX link] (if created)
> - Confluence: [page link] (if created)
>
> **Next steps:**
> 1. Create a PR with the Epic document for intake team review
> 2. Schedule architecture walkthrough (1 hour) with the technical partner
> 3. Schedule XD walkthrough (1 hour) with the design team
> 4. Once approved and merged, AE Feature Pod engineers can create OpenSpec proposals from this Epic using `/openspec-proposal`

---

## KB Enrichment Log

Every Epic generated by this command MUST include a KB Enrichment Log section:

```markdown
## KB Enrichment Log

### Gaps Identified & Queries Executed

| Gap/Question | KB Query | Result | Source |
|--------------|----------|--------|--------|
| [description] | "[exact query]" | Relevant/Insufficient | [Source, date] or N/A |

### KB-Sourced Context Applied

> [Quote or summary of relevant KB content]
> (Source: [document name], [date])

### Unresolved Gaps (KB Insufficient)

**KB query returned insufficient context for**: [gap description]
**Follow-up needed**: [specific question for stakeholder]
```
