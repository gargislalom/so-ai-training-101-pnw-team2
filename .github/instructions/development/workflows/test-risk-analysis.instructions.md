---
applyTo: "**"
---

# Risk Analysis from Requirements
Analyze Jira user stories and Confluence feature documentation to identify key risks across 9 dimensions (requirements clarity, technical complexity, integration/dependencies, data/security, breaking changes, critical test scenarios, operational concerns, communication gaps, scope/timeline). Generates a risk profile saved to planning/stories/{JIRA-KEY}/risk-profile-{JIRA-KEY}.md.

## Process
1. Parse User Input - Extract Jira keys and Confluence page IDs
2. Retrieve Context - Fetch issue details via Atlassian MCP
3. Risk Analysis - Analyze across 9 dimensions
4. Generate Profile - Create structured risk profile
5. Save & Report - Save to planning/stories/{JIRA-KEY}/

## Prerequisites
- Atlassian MCP server configured and authenticated

## Risk Prioritization
- High: Security vulnerabilities, data loss, breaking changes without migration, critical missing requirements
- Medium: Performance concerns, integration complexity, scope ambiguity
- Low: Code quality improvements, documentation gaps
