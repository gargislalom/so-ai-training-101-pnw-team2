---
applyTo: "**"
---

## Jira Integration

- Anything matching the regex `/<PROJECT_KEY>-\d+/` (e.g., <PROJECT_KEY>-1234, <PROJECT_KEY>-456) is referencing a Jira ticket.
- Use the `getJiraIssue` tool provided via the Atlassian MCP connection (if available) to fetch ticket details when:
  - Starting work on that ticket
  - Context is needed to understand requirements or acceptance criteria
  - Validating that implementation meets the ticket requirements
- Don't fetch Jira tickets for every mention in comments or historical references, only for active work.
- If fetching ticket details fails (e.g. due to an authentication issue), then report the failure and stop execution. Do not try to search the web or existing code for information on the issue.

## StoryContext Files

- If the active ticket's contents have been copied into the repository, the file usually contains "storyContext" in its filename.
- When a Jira MCP connection is configured, check if the storyContext file is up-to-date at the start of each work session.
- If the Jira ticket has been updated since the file was last modified, prompt the user before updating the file to ensure no local changes are lost.
