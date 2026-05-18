---
applyTo: "**"
---

# Process Gap Analysis

Process a gap analysis meeting transcript to identify gaps, create a summary, and generate Jira epic and stories.

## Input

A transcript file from a gap analysis meeting. Supported formats:
- `.vtt` (WebVTT caption file)
- `.docx` (Word document - requires extraction)
- `.txt` (Plain text)

## Workflow

### 1. Extract Content

**For .docx files on Windows:**
```powershell
Copy-Item "file.docx" "temp.zip"
Expand-Archive -Path "temp.zip" -DestinationPath "temp_extract" -Force
[xml]$doc = Get-Content "temp_extract/word/document.xml"
$ns = @{w="http://schemas.openxmlformats.org/wordprocessingml/2006/main"}
$texts = Select-Xml -Xml $doc -XPath "//w:t" -Namespace $ns | ForEach-Object { $_.Node.InnerText }
$texts -join "" | Out-File -FilePath "extracted.txt" -Encoding UTF8
# Clean up temp files after processing
```

**For .docx files on Mac:**
```bash
textutil -convert txt input.docx -output output.txt
```

### 2. Analyze Transcript

Identify and extract:

#### Meeting Metadata
- Date and duration
- Participants
- Feature/component being reviewed
- Environment (dev, staging, prod)

#### Gaps Identified
For each gap, capture:
- **Category**: Data display, UI/styling, functionality, integration, etc.
- **Description**: What's missing or incorrect
- **Current behavior**: What's happening now
- **Expected behavior**: What should happen
- **Fields affected**: Specific UI fields or data points
- **Business context**: Why this matters to users
- **Technical notes**: Implementation hints from discussion
- **Decisions made**: Any solutions agreed upon in meeting
- **Needs follow-up**: Items requiring business input

### KB-First Resolution

**Load the contents and fully understand `.cursor/rules/kb-enrichment.mdc`** for mandatory KB query requirements, execution patterns, and output format. The rule always applies to this file.

#### Action Items
- Follow-ups with business stakeholders
- Design updates needed
- Technical investigations required

### 3. Create Summary Document

Generate a markdown summary with:
- Executive summary
- Key gaps by category
- Decisions made during meeting
- Follow-up actions with owners
- User stories to be created

### 4. Generate User Stories

For each gap, create a user story with:

```markdown
## User Story

As a [user role], I want [goal] so that [benefit].

## Acceptance Criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] ...

## Technical Notes

[Implementation guidance from discussion]

## Source

Gap Analysis Meeting ([Date])
```

### 5. Create Jira Artifacts

**Before creating anything, confirm with user:**
- Epic name and description
- Number of stories to create
- Labels and assignments

#### Epic Structure
```
cloudId: "b2337559-d66e-4f18-9f0f-be409d56ac32"
projectKey: "<PROJECT_KEY>"
issueTypeName: "Epic"
summary: "[Feature] - Gap Analysis Fixes"
description: "[Summary of all gaps]"
additional_fields: {
  labels: ["gap-analysis", "[feature-area]"],
  customfield_10310: {"value": "None"},
  customfield_10343: {"value": "Intake Process"}
}
```

#### Story Structure
```
cloudId: "b2337559-d66e-4f18-9f0f-be409d56ac32"
projectKey: "<PROJECT_KEY>"
issueTypeName: "Story"
summary: "[Prefix]: [Gap description]"
description: "[User story with acceptance criteria]"
additional_fields: {
  labels: ["gap-analysis", "[feature-area]"],
  customfield_10310: {"value": "None"},
  customfield_10343: {"value": "Intake Process"},
  customfield_10014: "[Epic Key]"  // Link to parent epic
}
```

**Story Prefixes:**
- `FE:` - Frontend only
- `BE:` - Backend only
- `FE/BE:` - Full stack
- `INT:` - Integration/business input needed
- `SPIKE:` - Investigation/research

### 6. Clean Up

After processing:
- Delete temporary extraction files
- Confirm all Jira items created successfully
- Provide summary table with links

## Common Gap Categories

| Category | Description | Typical Stories |
|----------|-------------|-----------------|
| Human-readable codes | Numeric codes need descriptions | Lookup table integration |
| Field definitions | Unclear what data should display | Business clarification + update |
| UI styling | Doesn't match Figma designs | CSS/theme corrections |
| Missing functionality | Feature flag, button, section missing | Feature implementation |
| Data verification | Uncertain if data is correct | Investigation spike |
| Conditional display | Element shows in wrong context | Display logic fix |

## Mandatory Rules

- **NO ESTIMATES**: Never generate story points, days, weeks, or sprint assignments
- **Confirm before creating**: Show user complete preview before Jira creation
- **Source attribution**: Include meeting date in all stories
- **Clean transcripts**: Capture key quotes for context in stories
- **Labels**: Always include `gap-analysis` plus feature-specific labels

## Example Output

### Epic Created
| Key | Summary |
|-----|---------|
| <PROJECT_KEY>-2904 | Loan Details Overview - Gap Analysis Fixes |

### Stories Created
| Key | Summary | Type |
|-----|---------|------|
| <PROJECT_KEY>-2905 | FE/BE: Display human-readable descriptions for coded fields | Story |
| <PROJECT_KEY>-2906 | INT: Determine legal status display format | Story |
| <PROJECT_KEY>-2907 | FE/BE: Display P&I as Payment Amount | Story |
| ... | ... | ... |

## Atlassian MCP Reference

**Cloud ID**: `b2337559-d66e-4f18-9f0f-be409d56ac32`
**Project**: <PROJECT_KEY>
**Instance**: <JIRA_INSTANCE>

See `process-transcript.md` for additional MCP tool details and error handling.

