---
applyTo: "**"
---

Generate a tech-led facilitation script for a cross-functional design/tech/legacy-IT working session. The script equips the facilitator (Program Architect) to lead a 90-minute session where design shows screens, tech pressure-tests architecture, and the legacy IT lead (PJ Wilkins) validates or flags gaps.

**Goal**: Move the team from Wonder/Invention into Discernment - separate "great idea" from "great idea, but later" by assessing feature value, systematic complexity, and implementation difficulty.

**CRITICAL**: Never fabricate content. If information is ambiguous or missing from discovery, flag it as a discussion prompt rather than inventing an answer. The script should surface what we know and what we need to confirm, not fill gaps with speculation.

---

## Input

The user provides a topic string (e.g., "Warnings/Flags/Asset Categories", "Collections -> Loss Mit", "Batch Mgmt (Disbursements) & Payment Processing/Posting").

A single topic string can contain **multiple distinct topics** separated by `/`, `&`, `->`, or `,`. These are all part of one facilitation discussion - not separate sessions. The script should cover all of them with clear topic transitions, and the resulting discussion entry in workshops.json represents the full set of topics.

---

## Phase 1: Topic Resolution & Keyword Expansion

Parse the topic string into searchable terms. Build a keyword set from:

1. **Identify distinct topics**: Split the input on `;` first to find major topic boundaries (matching the session schedule format). Each major topic becomes a **topic group** that gets its own section in the script. If the input has no `;`, the entire string is one topic group.
2. **Explicit terms**: Within each topic group, split on `/`, `&`, `->`, `,` and whitespace to extract searchable terms (e.g., "Warnings/Flags/Asset Categories" → "warnings", "flags", "asset categories")
3. **Domain synonyms**: Related terms known in the mortgage servicing domain (e.g., warnings → "alerts", "codes", "DNC", "stop codes"; flags → "indicators", "status flags"; asset categories → "property type", "loan type", "collateral type")
4. **System names**: Systems commonly associated with the topic (inferred from workshops.json `systemsMentioned` data - do NOT assume, only use what's been cataloged)
5. **Feature area mapping**: Map the topic to `docs/discussions/` folder names and `requirements/features/` folder names

Present the keyword set to the user (grouped by topic if multiple topics are present) and ask: "These are the search terms I'll use for discovery. Should I add or remove any?"

Wait for confirmation before proceeding.

---

## Phase 2: Multi-Source Discovery (parallel agents)

### Agent 1 - Discussion & ODR Discovery (`explore`)

Search `docs/discussions/` for content relevant to the topic:

1. **Scan all domain folders** for keyword matches in folder names and file names
2. **Prioritize ODR folders** (`docs/discussions/{Domain}/odr/`) - these represent recent workshops and user observation sessions
3. For each matching discussion folder, read the **Summary** files (`Summary/*.md`) and **Implications** files (`Implications and Changes/*.md`)
4. **Also scan** non-ODR session folders that match keywords
5. Extract from each matching session:
   - Pain points and process gaps related to the topic
   - Business rules and trigger events mentioned
   - Downstream impacts described
   - User roles involved and their perspectives
   - Decisions already made
   - Open questions still unresolved

Return a structured inventory: `{ sessionPath, sessionType, date, keyFindings[], painPoints[], triggerEvents[], downstreamImpacts[], openQuestions[] }` per session.

### Agent 2 - Workshop & Systems Discovery (`explore`)

Search `docs/xd-playground/workshops/prototype/src/data/workshops.json`:

1. For each workshop's `buckets[].discussions[]`, check:
   - `title` and `keyTopics[]` for keyword matches
   - `systemsMentioned[].context` for topic-related system references
   - `sourcePath` for domain folder relevance
2. For each matching discussion, extract:
   - `systemsMentioned[]` entries with their `systemId`, `context`, and `mentionedBy`
   - `sessionType` to classify the source
   - `participants` to identify who has spoken to this topic
3. **Build the external systems map**: Collect ALL `systemsMentioned` entries across matching discussions. Deduplicate by `systemId`. For each system:
   - Look up the system in `docs/xd-playground/workshops/prototype/src/data/system-catalog.json` for its `name`, `description`, `labels`
   - Aggregate all `context` entries across sessions to build a composite picture of how the system relates to the topic
   - Note which speakers mentioned it and in what context

Also scan:
4. **Prototype artifacts**: Check `docs/xd-playground/` for domain folders matching the topic (wireframes, discussion guides, discovery docs, prototype READMEs)
5. **Requirements artifacts**: Check `requirements/features/` for PRDs and epics related to the topic

Return: `{ matchingDiscussions[], externalSystemsMap[], prototypeArtifacts[], requirementArtifacts[] }`

### Agent 3 - KB Technical Enrichment (`shell`)

Query the AWS Bedrock knowledge base for technical context on the topic. Run queries for:

1. **Domain understanding**: `"[topic] workflow process in mortgage loan servicing"`
2. **System integrations**: `"[topic] system integration technical architecture"`
3. **Legacy system behavior**: `"[topic] legacy system behavior current state"`
4. **Known gotchas**: `"[topic] technical risks pitfalls edge cases"`

```bash
aws bedrock-agent-runtime retrieve \
  --profile local-development \
  --knowledge-base-id JOVETQBNBE \
  --retrieval-query text="[contextual query]" \
  --retrieval-configuration 'vectorSearchConfiguration={numberOfResults=5}' \
  --query 'retrievalResults[].content.text' \
  --output text
```

Use `required_permissions: ["all"]` for network access. Evaluate each result for relevance per the `kb-enrichment.mdc` rule before including.

**Troubleshooting - Expired AWS Token**: If the query fails with an expired token or credentials error, ensure the command is using `--profile local-development`. If it still fails, run `aws sso login --profile local-development` and alert the user to complete the SSO sign-in from their browser before retrying.

Return: relevant KB context with source attribution, plus a list of gaps where KB returned insufficient context.

---

## Phase 3: Synthesis & Script Generation

Using the combined discovery results, build the facilitation script. The script is a markdown document structured for the facilitator to print or reference on a second screen during the session.

### Script File Location

Save to: `docs/discussions/Tech-Readout/facilitation-scripts/{date}_{topic-slug}_Facilitation-Script.md`

Create the `facilitation-scripts/` directory if it doesn't exist.

### Script Structure

```markdown
# Tech Facilitation Script: {Topic}

**Date**: {session date}
**Duration**: {~90/N minutes, where N = number of topics sharing the session slot. If solo topic, 90 minutes. Note which other topics share the session.}
**Facilitator**: Tristan Leonard (Program Architect)
**Format**: Tech-led working session with design screen support

## Attendees & Roles

| Name | Role | What They Bring |
|------|------|-----------------|
| Tristan Leonard | Facilitator / Program Architect | Technical architecture, integration mapping |
| PJ Wilkins | Legacy IT Lead | Legacy system knowledge, integration gotchas |
| Julie Lowe | Lead Designer | Design direction, prototype screens |
| Shriya Garg | Designer | Prototype walkthroughs, UX rationale |
| Tess Osburn | Designer | Prototype walkthroughs, UX rationale |
| Ying Lu | Product Solution Owner | PRD requirements, user validation needs |
| Prekshya Singh | Product Strategist | Feature prioritization, business value |
| Tom Setterlund | Dev Lead | Technical leadership, build feasibility |
| Dustin Patrick | Intake Architect | Architecture, feature scope |
| Chris Hairr | Program Architect | Architecture, integration mapping |
| Brian Moss | Product Owner | Product requirements, business value |
| Bijayata Shrestha | Business Analyst | Requirements analysis, domain knowledge |

## Session Goals

1. **Confirm domain understanding**: Recap what we know about {topic} from workshops, ODR sessions, and prototype feedback
2. **Map the integration landscape**: Identify every external system, API, and data flow that touches {topic}
3. **Surface technical gotchas**: Have PJ validate our understanding and flag what we're missing
4. **Assess feasibility**: For each planned capability, gauge implementation difficulty and systematic complexity
5. **Identify gaps for Eureka**: Determine what questions need user input during the upcoming in-person sessions

## Pre-Session Prep

### Screens to Have Ready

{List specific prototype screens, wireframes, or design artifacts discovered in Phase 2. Reference file paths so design can open them.}

### Reference Documents

{List PRDs, epics, discussion summaries, and implications docs most relevant to the topic. Include file paths.}

---

## Part 1: Domain Context Recap (~15 min)

> "Let's start with what we know. Here's our current understanding of {topic} based on workshops, user observations, and design exploration."

**Multi-topic sessions**: When the discussion covers multiple distinct topics, organize Part 1 through Part 4 with clear sub-headings per topic (e.g., `### Warnings`, `### Flags`, `### Asset Categories`). Shared context that spans topics goes in a leading section before the per-topic breakdowns.

### What We Know

{Synthesized summary of the domain understanding from all discovery sources. Organize by sub-topic. Each point should cite its source session.}

### What Users Told Us

{Pain points, process descriptions, and workflow observations from ODR sessions. Speaker-attributed where possible.}

### What Design Has Proposed

{Summary of prototype/wireframe approach. Reference specific screens.}

**Facilitator prompt**: "PJ, does this match your understanding of how {topic} works today? What are we getting right, and what are we missing?"

---

## Part 2: External Systems & Integration Map (~20 min)

> "Now let's talk about the systems. Here's every integration point we've identified that touches {topic}."

### Systems Map

{Table of all external systems discovered, organized by integration type:}

| System | What It Does for {Topic} | Integration Type | Mentioned By | Session Source |
|--------|--------------------------|------------------|--------------|----------------|
| {systemName} | {context from workshops.json} | {Read/Write/Bidirectional/Event} | {speakers} | {session} |

### Integration Architecture Diagram

{Generate a mermaid flowchart showing <TEAM_NAME> at the center with connections to each external system. Label each edge with the integration mechanism (API, SFTP, Database, Manual, Hybrid). Group systems by their <TEAM_NAME> strategy (Replace, Integrate, Replicate Adapter, Keep Manual). Use the `system-catalog.json` fields `integrationMethod` and `<PRODUCT_SLUG>Strategy` for accuracy. Only include systems that are NOT legacy/office/subsystem - focus on third-party, vendor, government, and external data systems.}

```mermaid
flowchart LR
    subgraph Replace ["Replacing (Legacy)"]
        {legacy systems being replaced}
    end

    SN["<TEAM_NAME>"]

    subgraph Integrate ["Integrate"]
        {systems <TEAM_NAME> will integrate with}
    end

    subgraph Adapter ["Replicate Adapter"]
        {systems getting new adapter implementations}
    end

    subgraph Manual ["Keep Manual"]
        {systems remaining manual}
    end

    {edges with integration method labels}
```

### System Overview

{For each non-legacy, non-office system in the systems map, provide a brief overview paragraph sourced from `system-catalog.json`. Include:}
- **What it is**: `description` from catalog
- **Business value for this topic**: Why it matters for {topic} specifically (from session context, not generic)
- **Integration mechanism**: `integrationMethod` from catalog
- **<TEAM_NAME> strategy**: `<PRODUCT_SLUG>Strategy` from catalog
- **Key detail**: One specific technical detail from `integrationDetails` relevant to {topic}

### Integration Complexity Assessment

{For each system, provide what we know about:}
- Data flow direction (inbound, outbound, bidirectional)
- Known constraints or limitations
- How <TEAM_NAME> plans to handle this integration

**Facilitator prompt**: "PJ, we've identified {N} systems that touch {topic}. Are we missing any? For each one, how critical is the integration - is it blocking, important, or nice-to-have?"

### Discussion Questions for the Room

{Generate specific technical questions based on gaps found during discovery. Frame each as a question the facilitator can ask the room.}

---

## Part 3: Trigger Events & Downstream Impacts (~20 min)

> "Let's walk through the cause and effect. When something happens in {topic}, what does it kick off?"

### Known Trigger Events

{List trigger events discovered across sessions. Use this format for each:}

**{Event Name} → {Consequence}**:
- **Trigger**: {What causes this event to fire}
- **Downstream**: {What happens next - systems, data flows, user-visible effects}
- **Cleared when**: {What resolves or completes this event, if applicable}
- (Source: {session name and date})

### Downstream Impact Chain

{Mermaid diagram showing the flow of events from trigger to downstream impact, including system touchpoints.}

**Facilitator prompt**: "When {specific trigger} happens, we think it affects {list}. PJ, does that chain look complete? Are there downstream systems we're not seeing?"

---

## Part 4: Feasibility & Complexity Assessment (~20 min)

> "Now let's put this together. For each capability we're planning, let's talk about how hard it actually is."

### Planned Capabilities

{Table derived from PRDs, epics, and prototype features. For each capability:}

| # | Capability | Value (H/M/L) | Systematic Complexity | Implementation Notes | Gaps |
|---|-----------|----------------|----------------------|---------------------|------|
| {n} | {capability name} | {from PRD/user feedback} | {from integration analysis} | {from tech discovery} | {open questions} |

**Value**: How mission-critical is this based on user feedback and business priority?
**Systematic Complexity**: How many systems does this touch and how gnarly are those integrations?

**Facilitator prompt**: "Looking at this table, where are we overestimating simplicity? Where are we underestimating value?"

---

## Part 5: Gap Identification & Eureka Planning (~15 min)

> "We have {N} weeks before we're back in Eureka with users. What do we need to bring to them?"

### Confirmed Understanding

{Items validated through this session - things we can move forward on with confidence.}

### Needs User Validation

{Items that require user input during Eureka sessions. For each:}
- What we think we know
- What specific question to ask users
- Which user role can answer it

### Needs Technical Deep Dive

{Items requiring further technical investigation before or during Eureka.}

### Parking Lot

{Items surfaced during the session that are important but out of scope for today.}

---

## Facilitator Notes

### If Discussion Goes Long on Part 2

Skip the Mermaid diagram in Part 3. Ask PJ to verbally walk through the trigger chain instead. Capture on whiteboard.

### If PJ Identifies a Major Unknown System

Pause the script. Spend 5 minutes having PJ explain the system, then slot it into the integration table. This is exactly the kind of insight these sessions are designed to surface.

### Key Phrases to Use

- "PJ, does that seem like a good layout, or are we missing something?"
- "Don't forget about..." - encourage PJ to call out systems or processes we haven't considered
- "How feasible is this given what we know about the legacy architecture?"
- "If we had to ship this in the first release, what's the minimum viable integration?"

### Anti-Patterns to Avoid

- Don't let the session become a prototype feedback session - redirect design details to a separate follow-up
- Don't deep-dive into UI specifics - keep focus on systems, data flows, and feasibility
- Don't let one system dominate the full 90 minutes - timebox each integration discussion
- Don't make architectural commitments in this session - capture decisions as "proposed" for further validation

---

## KB Enrichment Log

{Include per kb-enrichment.mdc rule}

## Discovery Sources

{List all sessions, documents, and KB queries that informed this script.}
```

---

## Phase 4: Approval Gate

Present the generated script to the user for review. Display:

1. The topic and keyword set used
2. Number of sessions discovered and referenced
3. Number of external systems mapped
4. Number of planned capabilities assessed
5. Number of gaps identified for Eureka

Ask: "Does this script cover what you need to facilitate the session? Would you like to adjust the emphasis, add discussion questions, or modify any section?"

Wait for confirmation before writing the file.

---

## Phase 5: Write Facilitation Script

1. Create `docs/discussions/Tech-Readout/facilitation-scripts/` directory if needed
2. Write the facilitation script to `docs/discussions/Tech-Readout/facilitation-scripts/{date}_{topic-slug}_Facilitation-Script.md`
3. Copy the script to the prototype site's content directory: `docs/xd-playground/workshops/prototype/public/content/Tech-Readout/facilitation-scripts/` (create the directory if needed)
4. **Update the acronym dictionary**: Check the facilitation script for acronyms not yet in `docs/xd-playground/workshops/prototype/src/data/acronyms.ts`. Add any new ones with their definitions. The site renders hover tooltips for every acronym in that dictionary across all markdown content (facilitation scripts, summaries, implications). Group new entries under the appropriate category comment (Systems, Domain, Financial, Regulatory, Technical, Process).

---

## Phase 5.5: Session Overview Page

After writing the facilitation script, check if other topics share the same session slot (same bucket in the schedule). If they do, generate or update a **bucket-level session overview** markdown file.

**File location**: `docs/discussions/Tech-Readout/facilitation-scripts/{date}_day-{N}-session-overview.md`

**Content structure** (participant-facing, condensed - NOT the full facilitator script):
- Session header: date, format, goal (one line)
- For each topic in the session (where N is the topic number):
  - `## Topic N: {Title} (~{minutes} min)` 
  - `### N.1 What We're Solving` - 4-6 bullet points of the core problems
  - `### N.2 Key Questions for the Room` - 3-5 questions the session will answer
  - `### N.3 Integration Architecture` - mermaid diagram from the facilitation script
  - `### N.4 Trigger Events & Downstream Impacts` - mermaid diagram from the facilitation script
  - Any other mermaid diagrams from the script (numbered sequentially, e.g., `### N.5 Interaction Dependency Map`)
  - `### N.{next} Planned Capabilities` - condensed table (# / Capability / Value / Complexity)
  - `### N.{last} Open Gaps for Eureka` - bullet list

**Key rules**:
- **Number all subsections** with topic prefix (e.g., `### 1.1 What We're Solving`, `### 2.1 What We're Solving`). This is required because the sidebar TOC uses heading slugs for scroll targeting - duplicate heading text creates duplicate slugs and the outliner highlights all matching sections instead of just the visible one.
- Pull all mermaid diagrams from the facilitation scripts verbatim (they render interactively on the site)
- Keep prose to bullet points - participants should listen and think, not read walls of text
- Deduplicate the attendees table (it's the same across topics in a session)
- Condense capability tables to 4 columns (drop Implementation Notes and Gaps detail)

**Data model**: Add `"overviewFile": "{path}"` to the bucket in `workshops.json`. The path is relative to `public/content/` (same as `facilitationFile`).

**Copy steps**: Copy the overview file to `public/content/` and ensure `scripts/copy-workshop-content.sh` handles the `overviewFile` field on buckets (it already does if this command has been run before).

**Site behavior**: The overview renders at `/#/{workshopId}/{bucketId}/overview` with the same mermaid rendering, acronym tooltips, and sidebar TOC as facilitation scripts. The sidebar shows a "Session Overview" nav item linking to the overview, plus links to each topic's facilitation script.

---

## Phase 6: Workshop Prototype Site Page (ALWAYS ASK FIRST)

After writing the facilitation script, ask: "Would you like me to create a page for this facilitation session in the workshop prototype site? It will show up under the March Tech Facilitation Sessions workshop with links to the source discussions, external systems, and related domains."

**If the user declines, skip to Phase 7.**

If approved, add a discussion entry to the `mar-2026-tech-facilitation` workshop in `docs/xd-playground/workshops/prototype/src/data/workshops.json`.

### Map Topic to Bucket

Match the topic to the correct bucket using the session schedule:

| Bucket ID | Date | Topics |
|-----------|------|--------|
| `day-1` | 2026-03-26 | Warnings/Flags/Asset Categories; Interactions/Tasks/Reminders → Event Log |
| `day-2` | 2026-03-27 | Chip Identifiers/Loan Summary/Financial Summary; Loan Details; Cashiering; Contacts |
| `day-3` | 2026-03-30 | Batch Mgmt/Disbursements & Payment Processing; Loan Payoff Quote; System Admin; SAP |
| `day-4` | 2026-03-31 | Collections → Loss Mit; Default History |

### Discussion Entry Structure

Add a discussion object to the matched bucket's `discussions` array:

```json
{
  "id": "{topic-slug}",
  "title": "{Topic Name}",
  "sourcePath": "Tech-Readout/facilitation-scripts",
  "facilitationFile": "{date}_{topic-slug}_Facilitation-Script.md",
  "duration": "{calculated: ~90/N minutes where N is the number of topics sharing the session slot}",
  "durationMinutes": "{calculated: 90/N rounded}",
  "sessionType": "Tech Facilitation",
  "participants": [
    { "name": "Tristan Leonard", "role": "Facilitator / Program Architect", "org": "<TEAM_NAME>" },
    { "name": "PJ Wilkins", "role": "Legacy IT Lead", "org": "SN IT" },
    { "name": "Julie Lowe", "role": "Lead Designer", "org": "<TEAM_NAME>" },
    { "name": "Shriya Garg", "role": "Designer", "org": "<TEAM_NAME>" },
    { "name": "Tess Osburn", "role": "Designer", "org": "<TEAM_NAME>" },
    { "name": "Ying Lu", "role": "Product Solution Owner", "org": "<TEAM_NAME>" },
    { "name": "Prekshya Singh", "role": "Product Strategist", "org": "<TEAM_NAME>" },
    { "name": "Tom Setterlund", "role": "Dev Lead", "org": "<TEAM_NAME>" },
    { "name": "Chris Hairr", "role": "Program Architect", "org": "<TEAM_NAME>" },
    { "name": "Brian Moss", "role": "Product Owner", "org": "<TEAM_NAME>" },
    { "name": "Bijayata Shrestha", "role": "Business Analyst", "org": "<TEAM_NAME>" }
  ],
  "keyTopics": ["{extracted from script - 3-5 key topics per topic group, covering all topics in the discussion}"],
  "artifacts": {
    "hasFacilitation": true,
    "hasSummary": false,
    "hasImplications": false,
    "hasTranscript": false
  },
  "order": "{next sequential in bucket}",
  "systemsMentioned": [
    "{populate from the external systems discovered in Phase 2, using systemId from system-catalog.json}"
  ],
  "relatedDiscussions": [
    {
      "workshopId": "{source workshop ID}",
      "bucketId": "{source bucket ID}",
      "discussionId": "{source discussion ID}",
      "relevance": "{one-line description of why this discussion is relevant}"
    }
  ],
  "relatedDomains": ["{domain names relevant to the topic, e.g. 'Bankruptcy', 'Foreclosure', 'Collections'}"]
}
```

### Population Rules

**`systemsMentioned`**: Populate from the external systems map built in Phase 2. Each entry must reference a `systemId` that exists in `system-catalog.json`. Use the session-specific context from the facilitation script, not generic descriptions.

**`relatedDiscussions`**: Populate from the discussions discovered in Phase 2 Agents 1 and 2. Include only discussions that directly informed the facilitation script content. Each entry links to a discussion in another workshop. The `relevance` field explains what this discussion contributed (e.g., "Payment posting workflow and fee allocation order observed in ODR session").

**`relatedDomains`**: List the high-level domain areas the topic spans. Use domain names matching existing workshop domains (e.g., "Bankruptcy", "Foreclosure", "Collections", "Loss Mitigation", "REO", "Payment Processing", "Cashiering").

### Rendering

The prototype site renders discussion pages with tab-based navigation in the sidebar. The tab behavior for tech facilitation sessions:

- **Facilitation Script tab**: Appears when `hasFacilitation: true`. Loads content from `public/content/{sourcePath}/{facilitationFile}`. This is the default view when the discussion has no summary.
- **Summary tab**: Only appears when `hasSummary: true`. For pre-session discussions, set `hasSummary: false` - the tab will not render. After the session, set `hasSummary: true`, add a `summaryFile`, and copy the summary to `public/content/`.
- **Related Discussions** appear as clickable cards below the content, linking to source workshop discussions
- **Related Domains** appear as chips in the sidebar
- **Systems Referenced** appear in the sidebar with links to the system inventory detail pages

### Content Delivery

The prototype site serves markdown from `docs/xd-playground/workshops/prototype/public/content/`. Every file referenced by `facilitationFile` or `summaryFile` must exist at `public/content/{sourcePath}/{filename}`. Phase 5 handles this copy for the facilitation script. If the copy is skipped, the site will show "content not yet available."

Write the updated `workshops.json`.

---

## Phase 7: Completion Summary

```
Facilitation script generated for: {topic}

Saved to: docs/discussions/Tech-Readout/facilitation-scripts/{date}_{topic-slug}_Facilitation-Script.md
Site page: {created at /#/mar-2026-tech-facilitation/{bucketId}/{topicSlug} | skipped}

Discovery coverage:
  Sessions referenced: {N} ({M ODR, N tech, O prototype, P general})
  External systems mapped: {N}
  Planned capabilities assessed: {N}
  Open gaps for Eureka: {N}
  KB queries executed: {N}
  Related discussions linked: {N}
  Related domains: {list}

Pre-session checklist:
  - [ ] Share script with Julie/Shriya/Tess so they can prep screens
  - [ ] Share systems map with PJ so he can review before the session
  - [ ] Print or have the script on a second screen during the session
  - [ ] Have a whiteboard or shared doc ready for capturing live additions
  - [ ] Review the site page at the prototype URL for completeness

After the session:
  - Process session notes using /process-transcript
  - Update the facilitation script with session outcomes
  - Feed confirmed findings back into PRDs using /workshop-update-tech-refinement
```

---

## Session Schedule Context

These sessions were proposed for the following dates. When generating a script, use the session date from this schedule if the topic matches:

| Date | Time | Topics |
|------|------|--------|
| 3/26 | 10:00-11:30 AM | Warnings/Flags/Asset Categories; Interactions, Tasks, Reminders pipeline into Event Log |
| 3/27 | 10:30 AM-12:00 PM | Chip Identifiers, Loan Summary, Financial Summary; Loan Details; Loan Level Balances & Payments (Cashiering); Contacts |
| 3/30 | 9:30-11:00 AM | Batch Mgmt (Disbursements) & Payment Processing/Posting; Loan Payoff Quote; System Admin/Payee/Next Servicer; SAP |
| 3/31 | 9:30-11:00 AM | Collections -> Loss Mit; Default History |

When multiple topics share a session date, the script should cover all topics for that date in a single document unless the user requests separate scripts.

**Time allocation**: Each session slot is 90 minutes total regardless of how many topics it contains. When generating separate scripts for topics in the same slot, divide time proportionally (e.g., 2 topics = ~45 min each, 3 topics = ~30 min each, 4 topics = ~22 min each). Adjust the Part timing allocations in the script accordingly and note the companion topic(s) in the Duration field.

---

## Mandatory Rules

- **NO ESTIMATES**: Never generate story points, days, weeks, or sprint assignments
- **NO FABRICATION**: Every claim must trace to a discovered source (session, KB, or artifact)
- **KB-FIRST**: Query knowledge base before flagging gaps as unresolved
- **SOURCE ATTRIBUTION**: Tag every finding with its session/document source
- **FACILITATOR-FIRST**: The script serves the facilitator, not the audience. Include facilitator-only notes, timing cues, and redirect prompts.
- **DISCERNMENT FOCUS**: Frame all discussion around feasibility, complexity, and priority - not ideation or user feedback
