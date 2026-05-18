---
applyTo: "**"
---

# Create JIRA Ticket

Creates a new JIRA ticket in the <PROJECT_KEY> project with proper formatting and required fields.

## Instructions

When creating a JIRA ticket, follow these steps:

### 1. Gather Required Information

Before creating the ticket, ensure you have:

**Required Fields:**
- **Title/Summary** - Brief, clear ticket title
- **Description** - User story format preferred:
  ```
  **As a** [role/user type]
  **I want** [feature/capability]
  **So that** [business value/benefit]
  
  [Additional context or details]
  ```
- **Acceptance Criteria** - Specific, testable requirements in checklist format

**Optional but Recommended:**
- **Assignee** - Team member to assign (prompt for account ID or use current user)
- **Priority** - Default to "3 - Medium" if not specified
- **Labels** - Tags for categorization

### 2. Required Custom Fields

The <PROJECT_KEY> project requires these custom fields:

- **Feature Flag** (`customfield_10310`) - Default: `{"id": "10202"}` (None)
- **Req Source** (`customfield_10343`) - Default: `{"id": "10236"}` (Other - Add Comment)
- **Team** (`customfield_10001`) - Default: `"e6c33d18-2c38-4c79-a53e-8f5d57bb7edb"` (AE Team)

### 3. Create the Ticket

Use the `mcp_atlassian_createJiraIssue` tool with these parameters:

```json
{
  "cloudId": "b2337559-d66e-4f18-9f0f-be409d56ac32",
  "projectKey": "<PROJECT_KEY>",
  "issueTypeName": "Story",
  "summary": "[Title from user]",
  "description": "[User story format with acceptance criteria]",
  "assignee_account_id": "712020:05cc41b5-7454-40eb-8533-6efcc3372cf9",
  "additional_fields": {
    "customfield_10310": {"id": "10202"},
    "customfield_10343": {"id": "10236"},
    "customfield_10001": "e6c33d18-2c38-4c79-a53e-8f5d57bb7edb"
  }
}
```

### 4. Format Guidelines

**Title:**
- Keep under 80 characters
- Be specific and descriptive
- Use format: `[Feature Area]: [Brief Description]`

**Description:**
- Use markdown formatting
- Include user story (As a/I want/So that)
- Add context or background information
- Link to related requirements or mockups if available

**Acceptance Criteria:**
- Use checkbox format: `* [ ] Criterion text`
- Make criteria specific and testable
- Include both functional and non-functional requirements
- Reference existing patterns to follow

### 5. Response Format

After successful creation, provide:
- Ticket key (e.g., <PROJECT_KEY>-2535)
- Direct link to ticket
- Summary of created content
- Any warnings or additional steps needed

### 6. Prompt for Missing Information

If any required information is not provided by the user, prompt for:

**Always Prompt For:**
- Title/summary if not provided
- Description content if not provided
- Acceptance criteria if not provided

**Optionally Prompt For:**
- "Should I assign this to you or someone else?"
- "What priority should this have? (Default: Medium)"
- "Are there any specific labels or tags to add?"

**Never Assume:**
- Do not make up technical details or requirements
- Do not infer business logic without confirmation
- Do not create placeholder acceptance criteria

## Example Usage

**User Request:**
> Create a ticket for implementing password reset functionality

**AI Response:**
> I'll create a JIRA ticket for password reset. To provide complete information, I need:
> 
> 1. **Description**: What's the business context? Who will use this feature?
> 2. **Acceptance Criteria**: What specific requirements should be met? For example:
>    - Email validation?
>    - Token expiration time?
>    - Success/error messages?
> 3. **Assignment**: Should I assign this to you?
>
> Or I can create it with standard defaults and you can refine it afterward.

## Reference

- **Cloud ID**: `b2337559-d66e-4f18-9f0f-be409d56ac32`
- **Project Key**: `<PROJECT_KEY>`
- **Default Team ID**: `e6c33d18-2c38-4c79-a53e-8f5d57bb7edb` (AE Team)
- **Current User Account ID**: `712020:05cc41b5-7454-40eb-8533-6efcc3372cf9` (Clayton Gibb)
- **Jira Instance**: `https://<JIRA_INSTANCE>`

## Common Issue Types

- **Story** - New features or functionality (most common)
- **Task** - Technical work or chores
- **Bug** - Defects or issues to fix
- **Epic** - Large body of work spanning multiple stories

## Troubleshooting

**Team field not setting:**
- Team field value must be a string Team ID, not an object
- Correct: `"customfield_10001": "e6c33d18-2c38-4c79-a53e-8f5d57bb7edb"`
- Incorrect: `"customfield_10001": {"id": "e6c33d18-2c38-4c79-a53e-8f5d57bb7edb"}`

**HTTP 503 errors:**
- Retry the request once or twice
- Jira API may experience temporary service issues

**Required field errors:**
- Always include Feature Flag and Req Source custom fields
- Use default values if user doesn't specify

