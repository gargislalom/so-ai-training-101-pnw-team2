---
applyTo: "**"
---

# Generate Implementation Plan

usage: /create-implementation-plan <PROJECT_KEY>-1234

Generate a detailed, AI-accelerated implementation plan for feature development following established workflow patterns.

## Context

**When to use**: Feature development, component creation, bug fixes requiring structured planning
**Problem it solves**: Creates systematic, thorough implementation plans with clear checkpoints and quality gates

## Requirements

### Required Inputs
- Feature description or user story
- At least one of:
  - JIRA ticket number (preferred - enables automatic context retrieval)
  - Requirements document
  - Acceptance criteria

### Optional Inputs
- Design mockups location
- Related documentation
- Specific technical constraints
- Integration requirements

### Validation Rules
- JIRA ticket format: Must match pattern (e.g., <PROJECT_KEY>-XXXX, LOAN-XXXX)
- Requirements must be clear enough to create actionable tasks
- Acceptance criteria should be testable and measurable

## Implementation Steps

### 1. Gather Context
**Action**: Collect feature information from user and JIRA (if applicable)
- Prompt for JIRA ticket number
- If JIRA provided, retrieve ticket details via JIRA MCP
- Prompt for additional requirements/AC if needed
- Ask about design mockups or related documentation
- Confirm understanding before proceeding

**Expected outcome**: Complete feature context with requirements, AC, and constraints

### 2. Analyze Codebase Patterns
**Action**: Search for similar implementations and integration points
- Search for related components/services
- Review existing test patterns
- Identify dependencies and integration points
- Check feature flag requirements
- Review UI/UX requirements against mockups

**Expected outcome**: Understanding of existing patterns to follow and integration requirements

### 3. Create Implementation Plan
**Action**: Generate detailed plan using AI-Accelerated Engineering workflow structure
- Create directory: `planning/features/{JIRA-ID}/`
- Generate `implementation-plan.md` with:
  - Overview (story, complexity, effort estimate)
  - Requirements summary
  - Technical approach
  - Implementation steps (Setup, Core Implementation, Testing, Code Review)
  - Files to create/modify
  - Testing strategy
  - Risk assessment
  - Definition of Done
  - Progress log placeholder

**Expected outcome**: Structured implementation plan ready for approval

### 4. Present Plan for Approval
**Action**: Present plan summary and wait for user approval
- Summarize key decisions
- Highlight effort estimate and complexity
- Present risk assessment
- Request explicit approval before implementation

**Expected outcome**: User approval or feedback for plan refinement

## Quality Checks

- [ ] Plan follows AI-Accelerated Engineering workflow structure
- [ ] All requirements mapped to implementation steps
- [ ] Testing strategy includes unit, integration, and manual tests
- [ ] Files to modify/create are specific and actionable
- [ ] Risk assessment includes mitigation strategies
- [ ] Definition of Done is comprehensive and measurable
- [ ] Plan respects existing architectural boundaries
- [ ] Implementation steps are incremental and verifiable
- [ ] Plan follows anti-verbosity standards (concise, actionable)

## Example Usage

### Example 1: With JIRA Ticket

**Input**:
```
Feature: Investor account creation form
JIRA: <PROJECT_KEY>-1234
```

**Agent Actions**:
1. Retrieves JIRA ticket <PROJECT_KEY>-1234 via MCP
2. Extracts requirements and AC from ticket
3. Asks clarifying questions if needed
4. Searches codebase for form patterns
5. Generates plan in `planning/features/<PROJECT_KEY>-1234/implementation-plan.md`
6. Presents summary for approval

**Output**:
```
planning/features/<PROJECT_KEY>-1234/
└── implementation-plan.md
```

### Example 2: Without JIRA Ticket

**Input**:
```
Feature: Add export to CSV functionality for investor list
Requirements: 
- Export all visible columns
- Respect current filters
- Include column headers
- Handle large datasets (>10k rows)
```

**Agent Actions**:
1. Prompts for JIRA ticket (user declines)
2. Uses provided requirements
3. Asks for acceptance criteria
4. Searches for existing export functionality
5. Creates plan with generated ID: `planning/features/EXPORT-001/implementation-plan.md`
6. Presents for approval

**Output**:
```
planning/features/EXPORT-001/
└── implementation-plan.md
```

## Prompt Flow

### Initial Prompt
```
I'll help you create a detailed implementation plan. Let me gather the necessary information:

1. Do you have a JIRA ticket number for this feature?
   - If yes: I'll retrieve the ticket details automatically
   - If no: I'll need you to provide requirements and acceptance criteria

2. What is the feature you want to implement? (Brief description)

3. Do you have:
   - Design mockups? (provide path if available)
   - Related documentation?
   - Specific technical constraints?
```

### With JIRA Ticket
```
Great! I found JIRA ticket {JIRA-ID}: {Title}

Retrieved from JIRA:
- Description: {summary}
- Acceptance Criteria: {criteria}
- Priority: {priority}

Let me analyze the codebase for similar patterns...

[Agent searches codebase]

I have a few clarifying questions:
1. {question based on requirements}
2. {question about technical approach}

After you answer, I'll create a detailed implementation plan.
```

### Without JIRA Ticket
```
No problem. Please provide:

1. Detailed requirements (what should the feature do?)
2. Acceptance criteria (how will we know it's complete?)
3. Any technical constraints or preferences
4. Related features or integrations

I'll use this to create a comprehensive implementation plan.
```

### Plan Presentation
```
Implementation plan created: planning/features/{ID}/implementation-plan.md

Summary:
- Complexity: {Low/Medium/High}
- Estimated Effort: {X hours/days}
- Files to modify: {count}
- New files: {count}

Key Technical Decisions:
1. {decision with rationale}
2. {decision with rationale}

Potential Risks:
1. {risk and mitigation}

Implementation Approach:
{2-3 sentence overview}

Please review the full plan. Ready to proceed with implementation?

Options:
✅ Approve plan and begin implementation
📝 Request changes to plan
❓ Discuss specific aspects
```

## Integration with JIRA MCP

When JIRA ticket number provided:

```typescript
// Pseudo-code for JIRA integration
1. Validate ticket format (project-key pattern)
2. Call JIRA MCP to fetch ticket:
   - Summary
   - Description
   - Acceptance criteria (from custom field or description)
   - Priority
   - Story points (if available)
   - Related tickets/epics
3. Extract structured information
4. Use in plan generation
5. Link back to JIRA ticket in plan
```

## Plan Template Structure

The generated plan follows this structure (from task-workflow-ai-accelerated.mdc):

```markdown
# {JIRA-ID}: {Feature Title}

## Overview
- **Story**: [JIRA link or description]
- **Complexity**: [Low/Medium/High]
- **Estimated Effort**: [Hours/Days]

## Requirements Summary
[Bullet points from JIRA or user input]

## Technical Approach
[2-3 paragraphs explaining strategy]

## Implementation Steps

### 1. Setup & Preparation
- [ ] Specific task with file references
- [ ] Specific task with expected outcome

### 2. Core Implementation
- [ ] Specific task with file references
- [ ] Specific task with expected outcome

### 3. Integration & Testing
- [ ] Unit tests (>90% coverage target)
- [ ] Integration tests
- [ ] Manual testing scenarios

### 4. Code Review & Quality
- [ ] Self code review checklist
- [ ] Expert code review (using persona)
- [ ] Address feedback

## Files to Create/Modify
- `path/to/file.tsx` - Brief description of changes
- `path/to/test.spec.tsx` - Test coverage

## Testing Strategy
- **Unit Tests**: [Approach and coverage]
- **Integration Tests**: [Approach]
- **Manual Tests**: [Specific scenarios]

## Risk Assessment
- **Risk**: [Description and mitigation]

## Definition of Done
- [ ] All acceptance criteria met
- [ ] Unit tests pass (>90% coverage)
- [ ] Code review approved
- [ ] Manual testing completed
- [ ] No linting errors
- [ ] Accessibility requirements met

## Progress Log
[Updated during implementation]
```

## Success Criteria

Plan is ready when:
- All requirements mapped to actionable tasks
- Each task is specific with file references
- Testing strategy covers unit, integration, manual
- Risks identified with mitigation strategies
- Definition of Done is comprehensive
- Plan approved by user before implementation begins

