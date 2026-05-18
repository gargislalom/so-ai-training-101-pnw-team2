---
applyTo: "**"
---

Process a meeting transcript into structured discussion documents. 

---

## Step 1: Metadata Collection

Before processing, prompt the user for the following information. Do NOT skip this step.

**Ask the user:**
1. **Meeting date** - When did this meeting take place? (default: today's date)
2. **Primary topic** - What is the main feature or topic discussed? (e.g., "Escrow", "Bankruptcy", "Payment-Posting")
3. **Feature area** - Which feature area does this map to? Check existing folders in `docs/discussions/` for matching topics.
4. **Workshop session?** - Read `docs/xd-playground/workshops/prototype/src/data/workshops.json` and list the existing workshops by `name`. Ask the user:
   > "Does this transcript belong to an existing workshop?"
   > 1. {list each existing workshop name}
   > 2. **Not part of a workshop**

   If the user selects a workshop, also ask whether this is a new bucket or an existing one (list the workshop's buckets by `label` and `subtitle`). Record the selected workshop ID and bucket for use in Step 5b.
5. **ODR session?** - Is this transcript from an ODR (Observe, Design, Refine) session? (yes/no). If the user selected a workshop in question 4, default to yes.

**Fallback behavior:**
- If the user cannot provide the date, attempt to extract it from the transcript content (look for date announcements at the start of the recording)
- If no date can be determined, default to today's date and explicitly note this assumption
- If the user cannot name the topic, scan the transcript for dominant themes and suggest up to 3 options for the user to confirm
- If the user selected a workshop, use the workshop's `domain` as the default feature area (the user can still override)

Wait for the user to confirm or provide this information before proceeding.

---

## Step 2: Transcript Parsing

Read the transcript file from `unprocessed-transcripts/`. Handle file formats:

### Handling .docx Files on Mac

If you encounter a `.docx` file, convert it first:

```bash
textutil -convert rtf /path/to/input.docx -output /path/to/output.rtf
```

Delete the original `.docx` after successful conversion.

### Handling .vtt Files (Microsoft Teams Transcripts)

VTT (WebVTT) files from Microsoft Teams have a distinct structure that differs from microphone-recorded TXT transcripts. Parse them as follows:

**Structure**: A VTT file consists of cue blocks separated by blank lines. Each cue has three parts:
1. A cue ID line (UUID-based, e.g., `7bbd1492-.../11-0`) - ignore this
2. A timestamp line (`HH:MM:SS.mmm --> HH:MM:SS.mmm`) - use for duration and ordering
3. One or more lines of dialogue wrapped in voice tags: `<v Speaker Name>text</v>`

**Speaker name extraction**: Speaker names appear inside `<v ...>` tags in one of two formats:
- **Named participants**: `Last, First (Org)` (e.g., `Leonard, Tristan (Slalom)`, `Wilkins, P.J.`). Normalize to `First Last` for all output (e.g., `Tristan Leonard`, `P.J. Wilkins`). Strip the parenthesized org suffix if present.
- **Phone-dialed participants**: `+18*******36` (masked phone numbers). These cannot be auto-resolved. When encountered, scan nearby dialogue for self-introductions (e.g., "my name is Mary Theuerkauf") and ask the user to confirm the mapping. If no self-introduction is found, ask the user to identify the participant.

**Word counting**: Strip all VTT markup before counting words:
- Remove `<v ...>` opening tags and `</v>` closing tags
- Remove cue ID lines and timestamp lines
- Remove the `WEBVTT` header
- Count only the remaining spoken words

**Overlapping cues**: VTT cues are NOT strictly chronological - cues from different speakers can overlap in time. When counting words and segments:
- Count each cue's words once (do not deduplicate overlapping speech)
- A "segment" for speaker contribution stats is a contiguous run of cues from the same speaker (adjacent cues with the same speaker name that are not interleaved by another speaker's cue, when sorted by start timestamp)

**Duration**: Use the earliest cue start timestamp and the latest cue end timestamp to compute session duration.

### Handling .txt Files (Microphone-Recorded Transcripts)

TXT files from AWS Transcribe follow a simpler format:
- Header lines starting with `#` (metadata about the transcription)
- Speaker turns formatted as `[HH:MM:SS --> HH:MM:SS] Speaker Name:\n` followed by their dialogue
- Speaker names are already in `First Last` format
- Turns are chronological and non-overlapping

**Word counting**: Count all words in dialogue lines. Exclude header lines (starting with `#`), timestamp brackets, and speaker label lines.

**Duration**: Use the first and last timestamps in the file.

### Processing

1. Read the full transcript, applying the format-specific parsing rules above
2. Identify speakers and their roles (if announced at meeting start)
3. Extract the main discussion threads, grouping related exchanges
4. Identify any explicit decisions made (statements with clear outcomes, owners, or next steps)
5. Note areas of disagreement or unresolved discussion
6. Identify action items with owners
7. Identify third-party systems, external tools, vendor products, government entities, data sources, and integrations that are **substantively discussed** in the transcript. A system qualifies only if it meets the **summary-or-implications threshold**: the discussion about the system is significant enough to warrant mention in the Summary or Implications document. A single name-drop in a list, passing reference, or incidental mention does NOT qualify. The system must be discussed with enough context that you can write a meaningful 1-2 sentence description of how it relates to the session topic.

**CRITICAL**: Do NOT inject information that was not discussed in the meeting. Do NOT query the knowledge base. Do NOT infer requirements. Produce a faithful summary of what was actually said.

**CRITICAL**: Do NOT infer systems based on domain knowledge. If a session discusses payment posting, do NOT assume SAP is involved unless a speaker says "SAP" (or a recognized alias). If a session discusses document management, do NOT assume Documentum unless someone names it. The `systemsMentioned` list must be provably grounded in the transcript text and must pass the summary-or-implications threshold.

---

## Step 3: Generate Discussion Documents

Create the following folder structure using the confirmed metadata:

**If the user confirmed this is an ODR session**, nest the discussion under an `odr/` sub-folder within the feature area:

```
docs/discussions/{Topic}/odr/{Date}/
├── Raw/{date}-{topic}_Transcript.{extension}
├── Summary/{date}-{topic}_Summary.md
└── Implications and Changes/{date}-{topic}_Implications.md
```

**If the user confirmed this is NOT an ODR session**, use the standard layout:

```
docs/discussions/{Topic}/{Date}/
├── Raw/{date}-{topic}_Transcript.{extension}
├── Summary/{date}-{topic}_Summary.md
└── Implications and Changes/{date}-{topic}_Implications.md
```

### Summary Document

The summary should include:
- **Meeting metadata**: Date, duration (if determinable), participants
- **Topics discussed**: Organized by discussion thread, not chronologically
- **Key points**: What was agreed, what was debated, what was deferred
- **Action items**: Who committed to doing what, with any stated timelines
- **Open questions**: Items explicitly left unresolved

### Implications and Changes Document

The implications document should include:
- **Business implications**: How discussed items affect the product or users
- **Technical implications**: Architecture, integration, or implementation considerations that were raised
- **Process implications**: Changes to workflows, meeting cadences, or team responsibilities
- **Documentation updates needed**: Which existing docs may need revision based on this discussion

### Decision Records

For each decision identified in the transcript, create a decision file in `docs/discussions/Decisions/`:
- **Naming format**: `{date}_{topic}_{slug-of-decision}.md`
- **Include**: Decision ID, Title, Details, Impact, Owner, Status, Resolution Date, Meeting Location
- **Link**: Back to the summary and implications documents

---

## Step 4: Approval Gate

**STOP and present the generated summary to the user for review.**

Display:
1. The summary document content
2. A list of decisions extracted (with owners)
3. The proposed folder structure and file names

Ask: "Does this summary accurately reflect the meeting? Would you like me to revise anything before writing the files?"

- If the user approves, proceed to Step 5
- If the user requests revisions, incorporate feedback and re-present

---

## Step 5: Write Files

Once approved:
1. Copy the raw transcript to the `Raw/` subfolder
2. Delete the original transcript from `unprocessed-transcripts/`
3. Write the Summary document
4. Write the Implications and Changes document
5. Write any Decision records

Do NOT:
- Create PRDs or requirements documents (use `/create-prd` for that)
- Create epic documents (use `/create-epic` for that)
- Push to Confluence or Jira
- Query the knowledge base
- Generate work estimates

---

## Step 5b: Update Workshop Registry

**Skip this step if the user selected "Not part of a workshop" in Step 1.**

The workshop and bucket were already identified during Step 1 metadata collection. Use those selections here.

### New Workshop (if needed)

If the user indicated the session belongs to a workshop that doesn't exist yet, collect the required fields: `id`, `name`, `domain`, `description`, `icon`, `themeColor`, `themeBg`, `startDate`, `endDate`, `location`, and `tags`. Add the new workshop to the `workshops` array in `docs/xd-playground/workshops/prototype/src/data/workshops.json`.

**Icon sync**: The `icon` value must have a matching entry in the `ICON_MAP` in `docs/xd-playground/workshops/prototype/src/components/WorkshopCard.tsx`. If the chosen icon string is not already in that map, add the corresponding MUI icon import and map entry. Unrecognized icon strings silently fall back to a gavel icon.

### New Bucket (if needed)

If the user indicated a new bucket is needed, collect the required fields: `id`, `label`, `subtitle`, and `date`. Add the new bucket to the workshop's `buckets` array.

### Workshop Date Range

If the session date falls outside the workshop's `startDate`/`endDate` range, extend the range to include it.

### Add Discussion Entry

Add a new discussion object to the selected bucket's `discussions` array. Populate the fields from the transcript metadata and generated documents:

- `id` - kebab-case slug derived from the discussion title
- `title` - the discussion title from Step 1
- `sourcePath` - relative path from `docs/discussions/` to the discussion folder (e.g., `Insurance/odr/2026-02-23-Workshop-D4-Force-Placed-Insurance`)
- `summaryFile` - relative path within the discussion folder to the summary file
- `implicationsFile` - relative path within the discussion folder to the implications file
- `duration` - extracted from transcript if possible, otherwise ask the user
- `durationMinutes` - numeric equivalent
- `wordCount` - count from the raw transcript
- `sessionType` - inferred from the transcript content (e.g., "Observation", "Workshop", "Prototype Demo", "Technical Deep Dive")
- `participants` - array of `{ name, role, org }` objects extracted from the transcript. **Use full names** (first and last) for every participant. The `org` field must be one of these four canonical values:
  - `<TEAM_NAME>` - <TEAM_NAME> consultants and contractors
  - `SN Admin` - SN leadership, management, and administrative stakeholders
  - `SN IT` - SN developers, technical leads, and IT staff
  - `SN Users` - SN servicing staff, operational users, supervisors, and SMEs (includes cashiering, call center, bankruptcy, foreclosure, insurance, loan maintenance, lien release, collections, REO, and similar operational roles)

  If a participant's org is unclear from the transcript, ask the user before assigning one.
- `keyTopics` - array of 3-5 key topics from the summary
- `artifacts` - set `hasSummary`, `hasImplications`, and `hasTranscript` to `true`
- `order` - next sequential number within the bucket's existing discussions
- `systemsMentioned` - array of third-party systems referenced in the session (see **System Catalog** below)

### System Catalog

The system catalog lives in `docs/xd-playground/workshops/prototype/src/data/system-catalog.json`. This is the central registry of all third-party systems, tools, and integrations discovered across workshops. Each key is a stable kebab-case `systemId`.

**For each system identified in Step 2.7**, check whether it already exists in `system-catalog.json`:

- **If it exists**: use the existing `systemId` key.
- **If it appears new**: run a **deduplication check** before adding (see below). If the system is genuinely distinct from all existing entries, add it to `system-catalog.json` with:
  - A stable kebab-case `systemId` key (e.g., `lexisnexis`, `wall-street-journal`, `sap`)
  - `name` - display name (e.g., "LexisNexis / Accurint")
  - `description` - one-sentence description of what the system does in general (not SN-specific)
  - `url` - publicly available URL for the product/service (if applicable)
  - `labels` - one or more labels from the taxonomy below

**Deduplication Check**: Before adding a new system, verify it is not an alternate name, product variant, or component of an existing catalog entry. Two entries refer to the same system if they describe the same product, platform, or service - even when the transcript uses a different name.

Examples of duplicates that should reuse the existing ID:
- "Mitel IVR" and "IVR" are the same system (use existing `ivr`)
- "SAP Concur" and "Concur" are the same system (use existing `concur`)
- "MS SQL" and "SQL Server" are the same system (use existing `sql-server`)

A system is **distinct** and warrants a new entry when it serves a different function, is a separate product, or is operated by a different vendor - even if it integrates with an existing catalog system. For example, Protelesis (the Mitel reseller) is distinct from the IVR system itself.

**Label taxonomy**:
- `Core Platform` - primary servicing systems (ILS/Servicing Director, AMS, Service Access DB)
- `Accounting` - financial/GL systems (SAP)
- `Payments` - payment processing, lockbox, and check systems (APS Quest)
- `External Tools` - third-party software used by staff (LexisNexis, Nitro, Sherman Calculator)
- `External Data` - external data sources consumed by the platform (WSJ Money Rates, Federal Reserve, COSI)
- `Government/Regulatory` - government agencies and regulatory bodies (HUD, FHA, VA, USDA)
- `Public Records` - public records and property data sources (NETR Online, county recorder sites)
- `Communications` - phone, IVR, conferencing systems (Mitel IVR, Microsoft Teams)
- `Vendor Services` - outsourced vendor services (Bron, Lockbox, First Allegiance)

**Per-session `systemsMentioned` entries**: For each system referenced in the session, add an object to the discussion's `systemsMentioned` array:
```json
{
  "systemId": "lexisnexis",
  "context": "Skip tracing to find alternative phone numbers and addresses for unreachable borrowers",
  "mentionedBy": ["Kindle Funk"]
}
```
- `systemId` - must match a key in `system-catalog.json`
- `context` - how the system is used or referenced in this specific session (1-2 sentences)
- `mentionedBy` - full names of participants who referenced the system

**Summary-or-implications threshold (MANDATORY)**:

A system belongs in `systemsMentioned` only if it meets ALL of these criteria:
1. A speaker explicitly names the system in the transcript (case-insensitive word-boundary match)
2. The system's role or relevance is discussed with enough substance to appear in the Summary or Implications document - not just a passing name-drop
3. You can write a meaningful `context` sentence describing how the system relates to the session topic (not just "mentioned in passing")

**Remove** any system that fails criteria 2 or 3, even if it appears in the transcript. A fleeting reference like "we also do the IVR thing" in a list of payment channels does NOT qualify for a session about bankruptcy tech architecture.

Do NOT include systems based on inference, domain knowledge, or association (e.g., "this session discussed GL transactions, so SAP must be involved" is NOT valid).

Validate that every `systemId` used in `systemsMentioned` exists in `system-catalog.json` before writing. If any ID is missing, either add it (if it passes the novelty check) or remove it from `systemsMentioned`.

Write the updated `workshops.json` and `system-catalog.json` files.

> **Gravity recalculation**: The prototype site computes system gravity scores dynamically from four inputs: `integrationMethod` (system-catalog), `relatedSystems` length (system-catalog), workshop reference count (`systemsMentioned` in workshops.json), and `labels`/`integrationDetails` (system-catalog). Any change to these fields automatically affects gravity scores at render time. No separate gravity recalculation step is needed - verify the inputs are accurate and the scores follow.

### Maintain System Catalog Depth

For each system substantively discussed in the transcript (not just name-dropped), check its existing `system-catalog.json` entry and update:

- **`integrationDetails`**: Append new technical details discovered (e.g., bidirectional flow directions, specific API contracts, database table names, developer contacts)
- **`businessValue`**: Update if the session revealed new business context for the system
- **`relatedSystems`**: Add newly discovered system relationships
- **`integrationMethod`**: Update if the session clarified or corrected the integration approach

If a system was discussed at length but has a thin catalog entry (short `integrationDetails`, missing `businessValue`), enrich it from the transcript content. The gravity scoring algorithm rewards detailed `integrationDetails` (entries over 300 characters get a scope bonus).

### Maintain C4 Model

Check `docs/xd-playground/workshops/prototype/src/data/c4-model.json` for alignment:

- If a new external system was added to `system-catalog.json` with a non-manual `integrationMethod` (API, SFTP, EDI, SDK, Database, Hybrid, or Web Scraping), add it to `c4-model.json`'s `context.externalSystems` array with the appropriate `contextBoundary`. Systems with `integrationMethod` of "Manual" or "N/A" are excluded from the C1 architecture diagram by design.
- If a session corrected an integration method or strategy for an existing system, update the corresponding `c4-model.json` entry
- If a session revealed new `relatedSystems` connections, update the C4 model's `relatedSystems` arrays

### Maintain Acronyms

Scan the generated summary and implications files for all-caps terms (2+ characters) not yet in `docs/xd-playground/workshops/prototype/src/data/acronyms.ts`. Add new entries grouped under the appropriate category comment (Systems, Domain, Financial, Regulatory, Technical, Process). The site renders hover tooltips for every acronym in the dictionary across all markdown content.

### Update Computed Metrics

After updating `workshops.json`, also update `docs/xd-playground/workshops/prototype/public/computed-metrics.json`. This file drives the workshop dashboard (speaker contributions, KPIs, word counts).

**Per-session entry**: Add a key `{workshopId}/{discussionId}` with:
- `wordCount` - spoken words counted from the transcript using the format-specific rules from Step 2 (strip all markup, timestamps, metadata, cue IDs, speaker labels, and voice tags before counting)
- `durationMinutes` - from the `durationMinutes` field you just wrote to workshops.json
- `speakerContributions` - array of `{ name, words, segments, percentage }` for each speaker:
  - **For VTT files**: Count words per speaker by aggregating across all their cues (after stripping `<v>` tags). A "segment" is a contiguous run of cues from the same speaker when cues are sorted by start timestamp. Normalize `Last, First (Org)` names to `First Last`.
  - **For TXT files**: Count words per speaker from their dialogue turns. A "segment" is one speaker turn block.
  - Compute percentage as speaker words / total words. Sort by words descending.

**Speaker names must use full names** matching the `participants` entries in workshops.json. For VTT files, this means converting `Last, First (Org)` to `First Last`. For phone-number speakers, use the resolved name from Step 2. If the transcript uses first names only, map them to the full names from the participants list.

**Workshop speaker summaries**: After adding the session entry, rebuild the `{workshopId}/__speakerSummaries` array by aggregating word counts and segments for each speaker across ALL sessions in that workshop. Recompute percentages against the workshop-wide total word count.

**CRITICAL**: Every session added to workshops.json MUST have a corresponding entry in computed-metrics.json. Missing entries cause incomplete dashboard stats, wrong speaker rankings, and broken KPIs.

---

## Step 6: Next Steps Guidance

After writing files, inform the user:

> **Files created successfully.** To get these into the knowledge base:
> 1. Create a PR with these discussion documents
> 2. Have a meeting attendee or product team member review the PR
> 3. Merge to main (KB auto-syncs from `docs/` on merge)
>
> **When ready to create a PRD from these discussions**, use `/create-prd` which will canvass the full knowledge base for additional context.
>
> **When ready to create an Epic from an approved PRD**, use `/create-epic` which will auto-reference architectural conventions.
