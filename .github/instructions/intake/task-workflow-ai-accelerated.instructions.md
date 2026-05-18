---
applyTo: "**"
---

# AI-Accelerated Engineering Task Workflow

Comprehensive task workflow for code generation tasks that guides through discovery, planning, execution, review, and testing phases.

## Overview

This workflow ensures systematic, high-quality delivery of code generation tasks by following a structured approach with clear checkpoints, documentation, and quality gates.

**Applicable to**: Feature development, component creation, API integration, refactoring, bug fixes

**Requires**: JIRA story ID, feature requirements, acceptance criteria

## Workflow Phases

### Phase 1: Task Understanding & Discovery

**Goal**: Achieve complete clarity on requirements, scope, and constraints

#### 1.1 Requirement Analysis
- [ ] **Read and analyze** provided requirements, acceptance criteria, and mockups
- [ ] **Identify** the JIRA story ID (e.g., SPM-XXXX) - ask user if not provided
- [ ] **Review** related documentation in `docs/` directory
- [ ] **Check** for existing similar implementations in the codebase
- [ ] **Validate** understanding with stakeholder if requirements are unclear

#### 1.2 Context Gathering
- [ ] **Search codebase** for related components, services, or patterns
- [ ] **Review** existing test files for similar features
- [ ] **Identify** dependencies and integration points
- [ ] **Check** feature flag requirements
- [ ] **Verify** UI/UX requirements against mockups in `docs/mockups/`

#### 1.3 Technical Assessment
- [ ] **Evaluate** impact on existing architecture
- [ ] **Identify** potential breaking changes
- [ ] **Assess** complexity and effort required
- [ ] **Determine** if new dependencies are needed
- [ ] **Check** for accessibility requirements

---

### Phase 2: Task Planning

**Goal**: Create a detailed, actionable implementation plan with clear deliverables

#### 2.1 Implementation Plan Creation

Create a detailed plan file: `planning/features/{JIRA-ID}/implementation-plan.md`

**Plan Structure**:
```markdown
# {JIRA-ID}: {Feature Title}

## Overview
- **Story**: [Link to JIRA story]
- **Complexity**: [Low/Medium/High]
- **Estimated Effort**: [Hours/Days]

## Requirements Summary
- [Bullet points of key requirements]

## Technical Approach
- [High-level technical strategy]

## Implementation Steps
1. [ ] **Setup & Preparation**
   - [ ] Create/modify components
   - [ ] Setup Redux state management
   - [ ] Create service layer

2. [ ] **Core Implementation**
   - [ ] [Specific implementation tasks]

3. [ ] **Integration & Testing**
   - [ ] Unit tests
   - [ ] Integration tests
   - [ ] Manual testing

4. [ ] **Code Review & Quality**
   - [ ] Self code review
   - [ ] Expert code review
   - [ ] Address review feedback

## Files to Create/Modify
- [List of files with brief description]

## Testing Strategy
- [Unit test approach]
- [Integration test approach]
- [Manual test scenarios]

## Risk Assessment
- [Potential risks and mitigation strategies]

## Definition of Done
- [ ] All acceptance criteria met
- [ ] Unit tests pass (>90% coverage)
- [ ] Code review approved
- [ ] Manual testing completed
- [ ] No linting errors
- [ ] Accessibility requirements met
```

#### 2.2 Plan Validation
- [ ] **Review** plan for completeness and accuracy
- [ ] **Validate** estimated effort and complexity
- [ ] **Confirm** all requirements are addressed
- [ ] **Check** for missing dependencies or considerations

#### 2.3 Approval Gate
> **🛑 STOP**: Present plan to user and wait for approval before proceeding

**Present**:
- Summary of understanding
- Key implementation decisions
- Effort estimate
- Risk assessment
- Request explicit approval to proceed

---

### Phase 3: Task Execution

**Goal**: Implement the solution following the approved plan while maintaining quality standards

#### 3.1 Development Setup
- [ ] **Create** feature branch if needed
- [ ] **Setup** development environment
- [ ] **Install** any new dependencies
- [ ] **Configure** feature flags if required

#### 3.2 Implementation (Follow Plan Steps)
- [ ] **Work through** each step in the implementation plan
- [ ] **Update plan** with progress comments as you complete each step
- [ ] **Mark completed** subtasks with timestamps
- [ ] **Document** any deviations from original plan
- [ ] **Commit** code regularly with descriptive commit messages

#### 3.3 Progress Tracking
```markdown
## Progress Log
- [✅ 2024-09-18 10:30] Setup Redux slice and initial actions
- [✅ 2024-09-18 11:15] Created base component structure
- [🔄 In Progress] Implementing form validation logic
- [ ] Pending: API integration
```

#### 3.4 Quality Gates During Development
- [ ] **Follow** existing code patterns and conventions
- [ ] **Use** TypeScript properly (no `any` types)
- [ ] **Implement** proper error handling
- [ ] **Add** loading states and user feedback
- [ ] **Ensure** responsive design compliance
- [ ] **Include** accessibility attributes

---

### Phase 4: Code Review & Quality Assurance

**Goal**: Ensure code meets quality standards through systematic review

#### 4.1 Self Review
- [ ] **Review** your own code against the checklist
- [ ] **Test** all functionality manually
- [ ] **Check** for code smells and refactoring opportunities
- [ ] **Verify** all plan requirements are met

#### 4.2 Expert Code Review

**Trigger Expert Frontend Code Reviewer persona**:

```markdown
Please conduct a thorough code review using the Expert Frontend Code Reviewer persona for this implementation:

**Files to review**: [List of modified/created files]
**Context**: {JIRA-ID} - {Brief feature description}
**Focus areas**: [Any specific concerns or requirements]

Output the review to: `planning/features/{JIRA-ID}/code-review.md`
```

#### 4.3 Review Documentation
Create `planning/features/{JIRA-ID}/code-review.md`:
```markdown
# Code Review: {JIRA-ID}

## Review Date
{Date}

## Reviewer
Expert Frontend Code Reviewer (AI Agent)

## Files Reviewed
- [List of files]

## Review Summary
- **Status**: [APPROVED/CHANGES_REQUESTED/REJECTED]
- **Overall Quality**: [Rating and comments]

## Findings

### ✅ Approved Patterns
- [List of good implementations]

### ⚠️ Required Changes
- [List of issues that must be fixed]

### 💡 Suggestions
- [Optional improvements]

## Compliance Checklist
- [ ] TypeScript usage (no `any`)
- [ ] Material-UI patterns
- [ ] Redux patterns
- [ ] Performance considerations
- [ ] Error handling
- [ ] Accessibility
- [ ] Code reuse/DRY principle

## Action Items
- [Specific tasks to address review feedback]
```

#### 4.4 Address Review Feedback
- [ ] **Create** remediation plan for required changes
- [ ] **Implement** changes systematically
- [ ] **Update** implementation plan with review feedback section
- [ ] **Re-run** expert review if significant changes made

---

### Phase 5: Testing & Validation

**Goal**: Ensure functionality works correctly and meets all requirements

#### 5.1 Unit Testing
- [ ] **Write** unit tests for all new components
- [ ] **Write** unit tests for all new utilities/services
- [ ] **Write** tests for Redux slices and actions
- [ ] **Achieve** minimum 90% code coverage for new code
- [ ] **Run** all unit tests: `npm run test`

#### 5.2 Integration Testing
- [ ] **Test** component integration with existing features
- [ ] **Test** API integration if applicable
- [ ] **Test** Redux state management integration
- [ ] **Verify** feature flag functionality

#### 5.3 Manual Testing
- [ ] **Test** all user workflows end-to-end
- [ ] **Verify** responsive behavior on different screen sizes
- [ ] **Test** accessibility with screen reader
- [ ] **Validate** error handling and edge cases
- [ ] **Check** performance on slower devices/networks

#### 5.4 Quality Validation
- [ ] **Run** linting: `npm run lint`
- [ ] **Fix** all linting errors and warnings
- [ ] **Run** type checking: `npm run type-check`
- [ ] **Verify** no console errors in browser
- [ ] **Check** bundle size impact

---

### Phase 6: Completion & Documentation

**Goal**: Finalize implementation and ensure proper handoff

#### 6.1 Final Validation
- [ ] **Verify** all acceptance criteria are met
- [ ] **Confirm** all Definition of Done items are complete
- [ ] **Test** one final time in clean environment
- [ ] **Update** implementation plan with final status

#### 6.2 Documentation Updates
- [ ] **Update** relevant documentation in `docs/`
- [ ] **Add** component to style guide if applicable
- [ ] **Document** any new patterns or utilities
- [ ] **Update** API documentation if changed

#### 6.3 Handoff Preparation
- [ ] **Create** summary of changes for stakeholders
- [ ] **Document** any follow-up tasks or technical debt
- [ ] **Prepare** demo script if required
- [ ] **Update** project README if needed

---

## Quality Standards

### Code Quality Requirements
- **TypeScript**: Strict type checking, no `any` usage
- **React**: Functional components with hooks, proper memoization
- **Material-UI**: Theme-based styling, responsive design
- **Redux**: Consistent slice patterns, proper state management
- **Testing**: >90% coverage, meaningful test scenarios
- **Performance**: Optimized renders, lazy loading where appropriate

### Documentation Requirements
- **Implementation Plan**: Detailed, actionable, approved
- **Code Review**: Thorough evaluation with clear feedback
- **Progress Tracking**: Regular updates with timestamps
- **Test Documentation**: Coverage reports and test scenarios

### Review Checkpoints
1. **Requirements Understanding** - Before planning
2. **Plan Approval** - Before implementation
3. **Code Review** - After implementation
4. **Testing Validation** - Before completion
5. **Final Approval** - Before merge/deployment

---

## Templates and Examples

### Quick Start Checklist
For immediate task initiation:

1. [ ] Identify JIRA story ID
2. [ ] Create implementation plan in `planning/features/{JIRA-ID}/`
3. [ ] Get plan approval
4. [ ] Execute with progress tracking
5. [ ] Run expert code review
6. [ ] Address feedback and test thoroughly
7. [ ] Document completion

### Common File Locations
- **Implementation Plans**: `planning/features/{JIRA-ID}/implementation-plan.md`
- **Code Reviews**: `planning/features/{JIRA-ID}/code-review.md`
- **Progress Logs**: Updates within implementation plan
- **Test Coverage**: Generated in `coverage/` directory

This workflow ensures systematic, high-quality delivery while maintaining team standards and enabling efficient AI-accelerated development.