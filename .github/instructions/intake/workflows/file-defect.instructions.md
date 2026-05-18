---
applyTo: "**"
---

# File Defect

Search for existing Jira defects and either comment on duplicates or create a new bug ticket in the <PROJECT_KEY> project.

## Usage

Describe the bug you encountered, and this command will:
1. Search for similar existing bugs (open or recently closed within 30 days)
2. Show you potential matches
3. Either add a comment to an existing ticket or create a new one

## Examples

**Simple bug report:**
```
I found a bug where the loan details page crashes when I click the Documents tab
```

**Detailed bug report:**
```
Bug: When uploading a document larger than 10MB, the upload progress bar freezes at 50% 
and the document never appears in the list. This happens in Chrome on macOS.
```

## Instructions

### Step 1: Get Atlassian Cloud ID

Use `mcp_atlassian_getAccessibleAtlassianResources` to get the cloudId if not already known.

### Step 2: Parse User's Bug Description

Extract key information from the user's bug report:
- Main issue/symptom
- Keywords for searching (key nouns, actions, components)
- Any details about environment, steps, expected/actual behavior

### Step 3: Search for Existing Bugs

Use `mcp_atlassian_searchJiraIssuesUsingJql` with:
- **cloudId**: From Step 1
- **jql**: `project = <PROJECT_KEY> AND type = Bug AND (status != Closed OR updated >= -30d) AND text ~ "KEYWORDS"`
  - Replace KEYWORDS with 2-3 most relevant terms from user's description
  - Use OR between keywords: `text ~ "document upload" OR text ~ "freezes"`
- **fields**: `["summary", "status", "key", "updated", "description"]`
- **maxResults**: 10

### Step 4: Present Search Results

If matches found, display them clearly:
```
Found [N] potentially matching bugs:

1. <PROJECT_KEY>-123: [Issue Summary] 
   Status: [Status] | Updated: [Date]
   Description snippet: [First 100 chars]

2. <PROJECT_KEY>-456: [Issue Summary]
   Status: [Status] | Updated: [Date]
   Description snippet: [First 100 chars]

Does any of these match your issue?
- Type the ticket number (e.g., "123") if it's the same issue
- Type "no" or "new" to create a new ticket
```

If no matches found, proceed directly to Step 6 (Create New Bug).

### Step 5a: If User Confirms Match - Add Comment

Use `mcp_atlassian_addCommentToJiraIssue` with:
- **cloudId**: From Step 1
- **issueIdOrKey**: The ticket number user selected
- **commentBody**: Format as:
  ```
  Behavior still present as of [TODAY'S DATE]
  
  [User's original bug description]
  
  [Any additional context provided]
  ```

Confirm to user:
```
✓ Added comment to <PROJECT_KEY>-[NUMBER]
View ticket: [Construct URL if possible]
```

STOP HERE - workflow complete.

### Step 5b: If User Says No Match - Gather Missing Information

Analyze what template fields are missing from user's description. Prompt for each missing field:

**Required fields to check:**
1. **Title** - Extract or ask: "What should the bug title be?"
2. **Description** - Use user's main description (brief and concise summary of the issue)
3. **Environment** - Gather specific details:
   - Application (e.g., FE Loan Servicing, BE Accelerator)
   - Deployment environment (e.g., Dev, Acceptance, Prod)
   - Device/Browser
   - Accounts (if relevant)
4. **Steps to Reproduce** - Extract or ask: "What are the detailed steps to reproduce?"
   - Should be step-by-step numbered list
   - Can include setup requirements
   - Note if screenshots/videos would be helpful
5. **Expected Behaviour** - Ask: "What should happen? (behavior should align with implemented features or stakeholder expectations)"
6. **Actual Behaviour** - Extract from description or ask: "What actually happens? (how does it differ from expected?)"
7. **Additional Context / Notes** - OPTIONAL, ask if relevant:
   - What were you trying to do?
   - What does this block?
   - Any technical notes or potential solutions?

### Step 6: Create New Bug

Use `mcp_atlassian_createJiraIssue` with:
- **cloudId**: From Step 1
- **projectKey**: "<PROJECT_KEY>"
- **issueTypeName**: "Bug"
- **summary**: [Title from Step 5b]
- **additional_fields**: REQUIRED - Include these custom fields:
  ```
  {
    "customfield_10310": {"value": "None"},
    "customfield_10343": {"value": "Dev/QE Team Identified"}
  }
  ```
  (See `.cursor/rules/jira-ticket-fields.md` for details)
- **description**: Format as:
  ```
  ## Description
  [Brief and concise summary of the issue]
  
  ## Environment
  - Application: [e.g., FE Loan Servicing, BE Accelerator]
  - Deployment: [e.g., Dev, Acceptance, Prod]
  - Device/Browser: [e.g., Chrome on macOS, Safari on iOS]
  - Accounts: [if relevant]
  
  ## Steps to Reproduce
  1. [Step 1]
  2. [Step 2]
  3. [Additional steps as needed]
  
  [Note: Can include setup requirements or mention screenshots/videos if available]
  
  ## Expected Behaviour
  [What should happen - should align with implemented features or stakeholder expectations]
  
  ## Actual Behaviour
  [What actually happens - contrast with expected behavior]
  
  ## Additional Context / Notes
  [OPTIONAL]
  - What were you trying to do: [context]
  - What this blocks: [impact]
  - Technical notes or potential solutions: [if any]
  ```

Confirm to user:
```
✓ Created new bug: <PROJECT_KEY>-[NUMBER]
Title: [Bug Title]
View ticket: [Construct URL if possible]
```

### Error Handling

If MCP Atlassian calls fail:
- Check if Atlassian MCP server is configured
- Verify user has permissions in <PROJECT_KEY> project
- Provide clear error message with troubleshooting steps

## Bug Template

New bugs will be created with the following structure:

```
Title: [Extracted from your description]

## Description
Brief and concise summary of the issue being observed

## Environment
Captures information about where the issue was identified:
- Application: [e.g., FE Loan Servicing, BE Accelerator]
- Deployment: [e.g., Dev, Acceptance, Prod]
- Device/Browser: [e.g., Chrome on macOS]
- Accounts: [if relevant]

## Steps to Reproduce
Detailed step-by-step instructions (can include setup requirements):
1. [Step 1]
2. [Step 2]
3. [Step 3]
...

Note: Can include screenshots or video clips to provide visual aid

## Expected Behaviour
What should happen - behavior should align with already-implemented features 
or functionality expected by stakeholders

## Actual Behaviour
What actually happens - should contrast with Expected Behaviour

## Additional Context / Notes
[OPTIONAL] Additional information such as:
- What you were trying to do
- What this blocks
- Technical notes or potential solutions
```

I'll prompt you for any missing information needed to complete the template.

## Configuration Requirements

- Atlassian MCP integration must be configured
- Jira access to <PROJECT_KEY> project required
- Permissions needed: Create issues and add comments in <PROJECT_KEY> project
- Required custom fields configured (see `.cursor/rules/jira-ticket-fields.md`)

---

**Project**: <PROJECT_KEY>  
**Issue Type**: Bug  
**Search Window**: 30 days for closed/updated issues  
**Cloud ID**: b2337559-d66e-4f18-9f0f-be409d56ac32  
**Instance**: https://<JIRA_INSTANCE>

