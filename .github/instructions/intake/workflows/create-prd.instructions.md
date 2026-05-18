---
applyTo: "**"
---

Generate or update a Product Requirements Document (PRD) for a feature by synthesizing accumulated discussion documents and enriching with knowledge base context. This command is owned by the product team and runs AFTER transcripts have been processed and merged to main.

**CRITICAL**: Never fabricate content. If information is ambiguous or missing, ask the user. Batch clarifying questions (up to 3 at a time) rather than asking one at a time.

**CRITICAL**: Never generate work estimates (story points, days, weeks, sprints). Estimation is a human decision.

---

## Step 1: Feature Identification

Ask the user:
1. **Feature name** - Which feature is this PRD for? (e.g., "Escrow", "Bankruptcy", "Send Letters")
2. **Discussion sources** - Which discussion summaries should feed this PRD? Point to specific files in `docs/discussions/` or say "all discussions for [topic]"

Then:
1. Check `requirements/features/` for an existing PRD for this feature
2. Search `docs/discussions/{Topic}/` for all related discussion summaries
3. If an existing PRD is found, present it and confirm: "A PRD already exists for this feature. Do you want to update it with new discussion context, or start fresh?"

---

## Step 2: Knowledge Base Enrichment

Query the knowledge base for additional context. This is where KB enrichment happens (NOT during transcript processing).

Run multiple targeted queries rather than a single generic one. Each query should be a natural-language question or phrase scoped to what the PRD section actually needs.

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

**Run these queries (substitute the actual feature name):**

1. **Prior decisions**: `"What decisions have been made about [feature] processing and workflow?"`
2. **Business rules & servicing guidelines**: `"[feature] servicing guidelines borrower requirements validation rules"`
3. **Related PRDs / existing scope**: `"PRD product requirements for [feature] scope capabilities and prioritization"`
4. **Integration points**: `"How does [feature] integrate with other services and what are the upstream downstream dependencies?"`
5. **User workflows**: `"[feature] user workflow servicer operations borrower experience"`

**Adapting queries to the feature:**
- Skip queries that don't apply (e.g., skip "servicing guidelines" for a purely internal tooling feature)
- Add domain-specific queries when the feature warrants it (e.g., for escrow: `"escrow analysis annual calculation shortage surplus disbursement"`)
- If early queries reveal related features, run follow-up queries on those relationships (e.g., "How do escrow and insurance relate in the payment posting workflow?")

**Evaluate results**: Only use results that directly address this feature. Discard noise per the KB enrichment rule (`.cursor/rules/kb-enrichment.mdc`). Log every query executed and its relevance assessment in the KB Enrichment Log at the bottom of the PRD.

---

## Step 3: Generate PRD

Load the PRD template from `docs/templates/prd-template.md` and generate the PRD.

The template begins with an HTML comment (`<!-- ... -->`) that holds authoring-only instructions: PRD purpose and voice, traceability rules across Sections 4, 5, and 8, Section 7 readership, guidance not to add a generic “Design system: Material-UI…” bullet, and the full **change tracker** workflow (create alongside PRD, naming, template copy, ongoing logging). **Apply those instructions when drafting, but omit the HTML comment block from the generated PRD** so the delivered document matches what reviewers see in the template body (Document Information **Change tracker** row remains; there is no visible “Change tracking (required)” subsection).

**Content sources (in priority order):**
1. Discussion summaries and implications documents referenced by the user
2. Decision records related to this feature
3. KB-retrieved context (with source attribution)
4. Existing PRD content (if updating)

**For each section of the template:**
- Fill in what can be determined from the source material
- Mark sections with `[TBD - requires input]` when information is genuinely unavailable
- Never invent business rules, user workflows, or technical requirements not supported by source material

**Mandatory sections:**
- **Data and reporting impact** (Section 8 of template, subsection *Data and reporting impact*) - Assess whether this feature changes data structures, feeds, or reports the data and analytics team relies on. Use the template wording. If no impact, explicitly state that there is no impact on shared data definitions or reporting.
- **Documents Used to Generate This PRD** (Section 11) - List all discussion summaries, decision records, and KB sources used

**Requirements and scope (mandatory):** After drafting Sections 4, 5, and 8, complete the **Requirements and scope (consistency check)** in the PRD template (Section 8). Resolve every mismatch before presenting the PRD: no Section 4 requirement may depend on **Out of Scope** work; **Out of Scope** must not contradict Section 4; **In Scope** without a matching Section 4 item needs a requirement, removal, or a one-line note for supporting work. Document tradeoffs in Section 8 or Section 9 as appropriate.

---

## Step 4: Clarification Questions

Before presenting the PRD, identify the top 3 ambiguities or gaps. Present them to the user as a batch:

> **Before I finalize this PRD, I have a few questions:**
> 1. [Question about scope, business rule, or user workflow]
> 2. [Question about integration or dependency]
> 3. [Question about edge case or priority]

Incorporate answers into the PRD before presenting the full draft.

---

## Step 5: Technical Partner Enrichment

After the product review, offer to bring in a technical partner:

> **Would you like to add architectural context to this PRD?** A technical partner can review and enrich:
> - Section 7 (High-Level Technical Overview)
> - System context diagrams
> - Key integration points
> - Technical dependencies

If yes, present the PRD with placeholders for technical sections and note which areas need architectural input.

---

## Step 6: Approval Gate

**STOP and present the complete PRD to the user.**

Ask: "Does this PRD accurately capture the feature requirements? Does Section 4 align with Section 8 (requirements and scope consistent)? Would you like to revise anything before I write it?"

- If approved, proceed to Step 7
- If revisions requested, incorporate and re-present

---

## Step 7: Write PRD and Offer Publishing

Once approved:
1. Write the PRD to `requirements/features/{feature}/PRD - {Feature Name}.md`
2. Create the feature directory if it doesn't exist
3. **Change tracker (required)**: Copy `docs/templates/prd-change-tracker-template.md` to `requirements/features/{feature}/PRD - {Feature Name} - Change Tracker.md` (or the team’s equivalent naming convention). Set the document H1 to **`{PRD Name} change tracker`** where `{PRD Name}` matches the **PRD Name** field in the PRD Document Information table (same string as in the template, not necessarily the filename). In the PRD’s Document Information table, set **Change tracker** to a relative link to that file. In the change tracker, link back to the PRD and add an initial revision row (date, author, “Initial PRD published”, “All”, optional note).

Then offer Confluence publishing:

> **PRD written locally.** Would you like me to also:
> 1. **Search Confluence** for an existing PRD page for this feature
> 2. **Create a new Confluence page** under Big Live PRDs (page ID: 518324265)
> 3. **Skip Confluence** for now

### Confluence Integration (if requested)

**Cloud ID**: `b2337559-d66e-4f18-9f0f-be409d56ac32`
**Space**: <CONFLUENCE_SPACE>
**Parent Page**: Big Live PRDs (518324265)

1. Search for existing page: `mcp_atlassian_searchConfluenceUsingCql: title ~ "{Feature Name}" AND space = <CONFLUENCE_SPACE>`
2. If found, confirm update with user before overwriting
3. If not found, create new page under Big Live PRDs parent
4. Update local PRD with Confluence link at the top of the document

### GitHub Links in Confluence

When linking to local docs from Confluence, use full URLs:
```
https://github.com/<GITHUB_ORG>/intake/blob/main/requirements/features/{feature}/PRD%20-%20{Feature%20Name}.md
```

---

## Step 8: Next Steps Guidance

After writing:

> **PRD created.** Next steps:
> 1. Create a PR with this PRD for review
> 2. Have the product team and technical partner review
> 3. Merge to main (KB auto-syncs)
>
> **When ready to create Epics from this PRD**, use `/create-epic` which will auto-reference architectural conventions and create JIRA/Confluence artifacts.

---

## KB Enrichment Log

Every PRD generated by this command MUST include a KB Enrichment Log section at the bottom:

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
