---
applyTo: "**"
---

# Work Estimation Rule

## Context
Work estimation (story points, days, weeks, sprints) is a team-based activity requiring human judgment, team velocity knowledge, and contextual understanding.

## Rule

<critical>
**NEVER generate or suggest work estimates when creating or updating work items in Jira, Confluence, or any project management system.**

This includes:
- Story points
- Time estimates (hours, days, weeks, months)
- Sprint assignments or sprint counts
- Effort levels or t-shirt sizes
- Duration predictions
- Velocity-based projections
</critical>

## Rationale
- Estimation requires understanding team velocity and capacity
- AI lacks context on team skill levels and availability
- Estimates influence planning and commitments
- Inaccurate AI estimates create false expectations
- Human teams must own their estimates

## When Creating Jira Items

✅ **DO**:
- Create complete technical specifications
- Define acceptance criteria
- Document dependencies and blockers
- Link to relevant documentation
- Leave estimation fields empty/unset

❌ **DON'T**:
- Fill in story point fields
- Suggest time estimates in descriptions
- Recommend sprint assignments
- Include phrases like "this should take X days/weeks"
- Make complexity assessments that imply effort

## Exception

If a user **explicitly requests** an estimate for planning purposes, provide:
1. Clear disclaimer that it's a rough approximation
2. Multiple scenarios (optimistic, realistic, pessimistic)
3. List of assumptions and unknowns
4. Recommendation to validate with the team

## Enforcement

This rule applies to:
- Jira issue creation (epics, stories, tasks, bugs)
- Confluence page creation (PRDs, specs)
- GitHub issue creation
- Any work breakdown or planning activity
- Responses to questions about effort or timeline
