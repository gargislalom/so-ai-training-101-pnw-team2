# Refinement & Quality Checks


## From Draft to Ready

You've drafted your PRD - now it's time to polish it. This is where AI acts as your quality assurance partner, catching gaps, inconsistencies, and ambiguities that are easy to miss when you've been deep in document creation.

Think of it as having an experienced colleague review your work before it goes to stakeholders.

## Why Quality Checks Matter

A high-quality PRD:

- **Reduces back-and-forth**: Stakeholders can approve rather than question
- **Prevents scope creep**: Clear requirements reduce misinterpretation
- **Enables accurate estimation**: Engineering teams can plan confidently
- **Serves as single source of truth**: Everyone refers to the same document

## Quality Check 1: Completeness Assessment

### Ensure All Sections Are Covered

```{.markdown}
**Example Prompt: Completeness Check**

Review this PRD for a customer service chatbot and identify:

1. What sections are present vs. what's typically expected in a 
   comprehensive PRD for this type of project?
2. Which sections feel underdeveloped or lacking sufficient detail?
3. What questions would a technical team likely ask that aren't 
   answered in the current document?
4. What questions would a business stakeholder likely ask that 
   aren't answered?
5. Are there any standard sections missing for AI/chatbot projects 
   in regulated industries?

Current PRD:
[Paste your document]

Provide a detailed gap analysis.
```

**Expected Output:**
- Section completeness checklist
- Underdeveloped areas flagged
- Anticipated questions from different audiences
- Missing sections identified

### Deep Dive on Gaps

```{.markdown}
**Example Prompt: Section Development**

For the [Technical Architecture] section that you identified as 
underdeveloped, what information should be added?

Current content:
[Paste current section]

Provide:
1. What's missing that readers need to understand the approach?
2. Specific examples of details to add
3. Diagrams or visuals that would help
4. Related sections that should cross-reference this content
5. Questions this section should answer but doesn't yet
```

**Expected Output:**
- Specific content gaps within sections
- Recommendations for expansion
- Cross-reference suggestions
- Question-driven improvement guide

### Common Gaps AI Catches:

- **Success metrics defined** but no baseline or measurement plan
- **Functional requirements listed** but no acceptance criteria
- **Technical architecture described** but no scalability considerations
- **Integration points mentioned** but no data flow specifications
- **User personas defined** but no journey maps or workflows
- **Timeline provided** but no dependencies or critical path
- **Risks identified** but no mitigation plans
- **Budget mentioned** but no breakdown or contingency

### Output for PRD:

- Gap analysis report
- Checklist of sections to expand
- Specific questions to research or ask stakeholders

## Quality Check 2: Internal Consistency

### Ensure Alignment Across Sections

```{.markdown}
**Example Prompt: Consistency Check**

Review this PRD for internal consistency:

[Paste complete PRD or key sections]

Check for alignment:

1. **Objectives ↔ Requirements**: Do functional requirements align 
   with stated business objectives?
2. **Requirements ↔ Metrics**: Are success metrics measurable given 
   the proposed solution?
3. **Architecture ↔ Requirements**: Do technical architecture 
   decisions support all functional requirements?
4. **Timeline ↔ Scope**: Are timeline estimates realistic given the 
   scope of requirements?
5. **Risks ↔ Architecture**: Do identified risks match the technical 
   approach described?
6. **Resources ↔ Scope**: Are resource requirements consistent with 
   project scope?

Identify any contradictions, misalignments, or logical inconsistencies. 
For each issue, suggest how to resolve it.
```

**Expected Output:**

- Consistency issues flagged by type
- Contradiction identification
- Resolution recommendations
- Priority for addressing each issue

### Example Inconsistencies AI Finds:

- **Business objective**: "Reduce support costs by 30%" but **success metrics** don't include cost tracking
- **Requirement**: "Real-time responses" but **architecture** shows batch processing
- **Risk**: "SharePoint content quality issues" but **no requirements** for content governance
- **Timeline**: "3-month implementation" but **40+ complex requirements** listed
- **Scope**: "Pilot for orthopedic products only" but **requirements** mention cross-product integration

### Output for PRD:

- Consistency issues report
- Alignment recommendations
- Sections requiring revision
- Cross-reference updates needed

## Quality Check 3: Requirements Clarity & Testability

### Make Requirements Unambiguous and Verifiable

```{.markdown}
**Example Prompt: Requirements Clarity Check**

Review these requirements for clarity and testability:

[Paste requirements section]

For each requirement, assess:

1. **Specificity**: Is it specific and unambiguous, or vague and 
   open to interpretation?
2. **Testability**: Can this be verified/validated? How would you test it?
3. **Acceptance Criteria**: Does it have clear, measurable acceptance 
   criteria?
4. **Implied Requirements**: Are there implied requirements that 
   should be made explicit?
5. **Multiple Interpretations**: Could this requirement be understood 
   differently by different teams?

For problematic requirements:
- Flag the issue
- Suggest more specific language
- Provide measurable acceptance criteria
- Offer test cases that would validate it
```

**Expected Output:**

- Requirements marked as clear vs. needs refinement
- Specific rewrites for ambiguous requirements
- Acceptance criteria for each requirement
- Test case examples

### Example Transformations:

**Before (Vague):**
> "The chatbot should respond quickly to user queries"

**After (Clear & Testable):**
> "The chatbot shall provide an initial response within 2 seconds for 95% of queries, measured at the 95th percentile over a 24-hour period. Response time is measured from query submission to first token of response."

---

**Before (Ambiguous):**
> "Support multiple languages"

**After (Specific):**
> "Support English, Spanish, and French for text input and output with 90%+ translation accuracy measured against professional human translator benchmarks for medical device terminology."

---

**Before (Untestable):**
> "Provide a good user experience"

**After (Measurable):**
> "Achieve System Usability Scale (SUS) score of 75+ and Customer Satisfaction (CSAT) score of 4.0+ out of 5.0 in post-interaction surveys with minimum 100 responses."

### Refinement Prompt

```{.markdown}
**Example Prompt: Requirement Refinement**

These requirements are vague or untestable:

1. "Easy to use interface"
2. "Fast search capabilities"
3. "Secure data handling"
4. "Reliable performance"

For each one, provide:
- More specific, measurable language
- Quantifiable acceptance criteria (with thresholds)
- Test cases that would validate the requirement
- Any implied requirements that should be explicit

Context: Healthcare customer service chatbot with SharePoint 
integration, must be HIPAA compliant.
```

**Expected Output:**
- Refined requirement statements
- Measurable acceptance criteria
- Test validation approaches
- Related requirements surfaced

### Output for PRD:
- Updated requirements with clear acceptance criteria
- Test cases for validation
- Traceability to objectives
- Implementation guidance

## Quality Check 4: Traceability Analysis

### Ensure Every Requirement Has Business Value

```{.markdown}
**Example Prompt: Traceability Matrix**

Create a traceability matrix showing:

Business Objectives → User Needs → Requirements → Success Metrics

**Business Objectives:**
[Paste objectives]

**User Personas/Needs:**
[Paste user needs]

**Requirements:**
[Paste requirements]

**Success Metrics:**
[Paste metrics]

Analyze:

1. Which requirements don't clearly support a business objective? 
   (May be unnecessary scope)
2. Which business objectives lack supporting requirements? (Gaps)
3. Which requirements don't have measurable success criteria?
4. Are there "nice to have" requirements masquerading as "must haves"?
5. Can we trace the value chain from business goal → user need → 
   requirement → metric for top priorities?

Format as a matrix and provide gap analysis.
```

**Expected Output:**

| Business Objective | User Need | Requirement | Success Metric |
|-------------------|-----------|-------------|----------------|
| Reduce support costs 30% | Quick access to product docs | SharePoint search <3sec | 40% deflection rate |
| Improve satisfaction | 24/7 availability | Always-on chatbot | CSAT 4.0+ |

Plus:
- Orphaned requirements (no clear business value)
- Missing requirements (objectives not supported)
- Unmeasured requirements (no success criteria)

### Example Traceability Chain:

✅ **Complete Chain:**

- **Business Objective**: Reduce support costs by 30%
- **User Need**: Support agents need quick access to product documentation
- **Requirement**: Chatbot searches SharePoint and returns relevant documents within 3 seconds
- **Success Metric**: 40% of inquiries deflected from human agents

❌ **Broken Chain:**

- **Requirement**: "Support voice input"
- **Missing**: What business objective does this support? What user need? How do we measure success?

### Output for PRD:

- Traceability matrix
- Requirement prioritization validation
- Scope rationalization (remove orphans)
- Gap identification (add missing links)

## Quality Check 5: Assumption & Dependency Validation

### Make the Implicit Explicit

```{.markdown}
**Example Prompt: Assumption Identification**

Based on this PRD, what assumptions are we making that aren't 
explicitly stated?

[Paste PRD]

Consider assumptions about:

**User Behavior:**

- Will users actually use the chatbot?
- Will they trust AI-generated responses?
- Will they provide clear, complete queries?

**Technical Infrastructure:**

- Performance and reliability assumptions
- Data quality and availability
- API stability and backward compatibility

**Organizational Readiness:**

- Resources availability and commitment
- Stakeholder support and prioritization
- Change management capacity

**Data Quality:**

- SharePoint content is complete and accurate
- Documentation is up-to-date
- Metadata and tagging is consistent

**Third-Party Services:**

- Azure OpenAI capacity available when needed
- Service SLAs will be met
- Pricing remains stable

Also identify dependencies on:
- Other systems or teams
- External vendors or partners
- Decisions that haven't been made yet
- Prerequisites that must be completed first

For each assumption/dependency:
- How critical is it?
- What's the risk if it's wrong?
- How can we validate it?
- Who owns it?
```

**Expected Output:**

**Assumptions Table:**

| Assumption | Category | Risk if Wrong | Validation Method | Owner |
|-----------|----------|---------------|-------------------|-------|
| SharePoint contains complete product docs | Data Quality | High | Content audit | CS Manager |
| Users will refer customers to chatbot | User Behavior | Medium | Pilot user interviews | Training Lead |

**Dependencies Table:**

| Dependency | Type | Timeline | Owner | Risk |
|-----------|------|----------|-------|------|
| Azure OpenAI capacity allocation | Technical | Week 1 | IT Team | High |
| Content review and cleanup | Data | Weeks 2-4 | CS Team | Medium |

### Why This Matters:

Making assumptions explicit allows stakeholders to:
- Validate or challenge them *before* implementation
- Assign ownership for validation
- Plan contingencies if assumptions prove wrong
- Understand project risk profile

### Output for PRD:

- **Assumptions Section**: Explicit list with validation plans
- **Dependencies Section**: With ownership and timing
- **Validation Plan**: How and when to verify assumptions
- **Contingency Plans**: What if key assumptions are wrong

## Quality Check 6: Stakeholder Perspective Review

### Anticipate Stakeholder Reactions

```{.markdown}
**Example Prompt: Stakeholder Perspective Analysis**

Review this PRD from different stakeholder perspectives:

[Paste PRD]

**Executive Sponsor:**

- Will they understand the business value and ROI?
- Are risks adequately addressed without being alarming?
- Is the ask (resources, budget, timeline) clear and justified?
- What concerns might they raise?

**Engineering Team:**

- Can they build from this specification?
- Are technical requirements clear and complete?
- Are there technical red flags or concerns?
- What additional information will they need?

**Product Owner/Business Lead:**

- Is scope manageable and well-defined?
- Are priorities clear?
- Is there a path to value delivery in phases?
- What trade-offs might they question?

**Compliance/Legal:**

- Are regulatory requirements adequately covered?
- Are risks documented with mitigation plans?
- Is audit trail and documentation sufficient?
- What approval gates might they require?

**End Users:**

- Will this solve their actual problems?
- Are workflows realistic and practical?
- Is training and support addressed?
- What might cause them to resist or reject it?

For each perspective:
- Likely questions they'll ask
- Concerns they might raise
- Additional information they'd want
- What might cause them to not approve
- What would make them enthusiastic supporters

Provide specific, actionable insights.
```

**Expected Output:**

- Perspective-by-perspective analysis
- Anticipated questions and concerns
- Content gaps by audience
- Messaging recommendations

### Addressing Stakeholder Concerns

```{.markdown}
**Example Prompt: Pre-emptive FAQ**

Based on the stakeholder analysis, create a FAQ section that 
addresses likely concerns:

**For executives worried about ROI:**
Q: How confident are we in the 30% cost reduction target?
A: [Data-backed response]

**For engineers concerned about feasibility:**
Q: What if SharePoint search is too slow?
A: [Technical mitigation]

**For compliance worried about risk:**
Q: How do we ensure AI doesn't provide dangerous advice?
A: [Guardrails and escalation]

**For users worried about job security:**
Q: Will this replace customer service representatives?
A: [Augmentation, not replacement framing]

Format as Q&A pairs that could be included in appendix or used in 
presentations.
```

**Expected Output:**

- FAQ section addressing concerns
- Talking points for stakeholder conversations
- Risk communication strategies
- Value proposition framing by audience

### Output for PRD:

- **Executive Summary**: Tailored to decision-makers
- **Technical Appendix**: For deep-dive technical questions
- **FAQ Section**: Pre-emptive responses to likely concerns
- **Stakeholder Engagement Plan**: Who to brief, when, on what

## Quality Check 7: Readiness Assessment

### Is the PRD Ready for Stakeholder Review?

```{.markdown}
**Example Prompt: Readiness Scorecard**

Assess this PRD's readiness for formal stakeholder approval using 
these criteria:

[Paste PRD]

**Completeness** ✅❓❌
- Are all standard sections present and sufficiently detailed?

**Clarity** ✅❓❌
- Are requirements unambiguous and testable?
- Is technical language appropriate for mixed audience?

**Consistency** ✅❓❌
- Are there internal contradictions or misalignments?
- Do all sections support the same story?

**Feasibility** ✅❓❌
- Is the technical approach realistic and well-justified?
- Are timelines achievable given scope?

**Value** ✅❓❌
- Is the business case clear and compelling?
- Are benefits quantified?

**Risk** ✅❓❌
- Are major risks identified with mitigation plans?
- Is risk/reward balance acceptable?

**Actionability** ✅❓❌
- Could a team start implementation from this document?
- Are next steps and decision points clear?

For each criterion:
- Status (✅ Ready / ❓ Needs Work / ❌ Major Gaps)
- Specific issues if not ready
- Estimated effort to address
- Priority for fixing

Provide an overall readiness recommendation:
- Schedule stakeholder review now
- Fix minor issues first (est. X hours)
- Address major gaps before review (est. X days)
- Additional discovery required
```

**Expected Output:**

**Readiness Scorecard:**

| Criterion | Status | Issues | Effort to Fix |
|-----------|--------|--------|---------------|
| Completeness | ❓ | Missing deployment plan section | 2 hours |
| Clarity | ✅ | Requirements well-defined | - |
| Consistency | ❓ | Timeline/scope misalignment | 1 hour |
| Feasibility | ✅ | Approach validated with tech team | - |
| Value | ✅ | Strong business case with ROI | - |
| Risk | ❌ | No mitigation plans for top risks | 4 hours |
| Actionability | ❓ | Dependencies not clearly assigned | 2 hours |

**Overall Recommendation:** Needs Work - Address risk mitigation and clarify dependencies before stakeholder review (estimated 1 day)

### Output:
- Readiness determination
- Priority fixes list
- Time estimate to readiness
- Go/no-go recommendation for review

## The Iterative Refinement Loop

**Present This Workflow:**

**Draft → Quality Check → Refine → Quality Check → Stakeholder Preview → Final Polish**

Not a one-time pass, but iterative improvement.

### Practical Workflow:

1. **Run All Quality Checks** (in parallel)
   - Completeness
   - Consistency
   - Clarity
   - Traceability
   - Assumptions
   - Stakeholder perspective
   - Readiness

2. **Prioritize Findings**

```{.markdown}
**Example Prompt: Issue Prioritization**

Here are issues identified across multiple quality checks:

[Paste findings from all quality checks]

Prioritize these by:

**Blockers** (must fix before stakeholder review):
- Issues that would cause rejection or confusion
- Missing critical information

**Important** (should fix to avoid questions/rework):
- Issues that would trigger significant stakeholder questions
- Inconsistencies that undermine credibility

**Nice-to-Have** (polish but not critical):
- Improvements that enhance but aren't essential
- Minor formatting or style issues

For each priority tier, provide:
- Specific issues
- Estimated effort
- Recommended sequence
- Owner/action
```

3. **Create Action Plan**

**Expected Output:**
- Prioritized issue list
- Estimated effort for each
- Dependencies (what blocks what)
- Clear ownership
- Timeline to completion

4. **Execute Fixes and Re-Check**
   - Address blockers first
   - Run targeted quality checks on changed sections
   - Verify fixes didn't introduce new issues
   - Iterate until ready

## Before/After: The Quality Check Value

**Before AI Quality Checks:**

- Rely on personal experience for what to check
- Easy to miss inconsistencies when deep in the document
- No systematic completeness validation
- Stakeholder reviews surface gaps → rework loops
- Quality varies based on SO experience level
- First review rarely leads to approval

**With AI Quality Checks:**

- Comprehensive, systematic review every time
- Fresh perspective catches issues you've become blind to
- Consistent quality bar regardless of experience
- Stakeholder reviews focus on decisions, not gaps
- Higher first-pass approval rate
- More time spent on strategy, less on fixing basics

**The Result**: PRDs that are ready for approval, not just ready for feedback.

## Real Example for Your Deck

**Show the transformation:**

### Draft Requirement (Before):
> "The chatbot should be easy to use and provide good answers quickly"

### After Clarity Check:
> "The chatbot shall:
> - Achieve SUS (System Usability Scale) score of 75+ in user testing
> - Provide initial response within 2 seconds for 95% of queries
> - Answer queries correctly in 85%+ of cases, measured by user feedback (thumbs up/down)"

### Linked to Success Metrics:
> "Success Metric: CSAT score 4.0+ correlates with SUS 75+, 2sec response, 85%+ accuracy"

### Traced to Business Objective:
> "Business Objective: Improve customer satisfaction → User Need: Fast, accurate self-service → This Requirement → This Metric"

**This makes the value tangible and concrete.**

## Summary: The Complete Quality Workflow

1. **Completeness**: All sections present and developed
2. **Consistency**: No contradictions or misalignments
3. **Clarity**: Requirements are specific and testable
4. **Traceability**: Every requirement has business value
5. **Assumptions**: Implicit made explicit
6. **Stakeholder Perspective**: Anticipate and address concerns
7. **Readiness**: Go/no-go decision for review

**Timeline**: 1-2 days of quality checks and refinement vs. weeks of stakeholder rework

**Result**: First stakeholder review focuses on strategic decisions, not document gaps. Higher approval rate, faster time to project start.

---

## Congratulations!

You now have a complete, market-informed, risk-aware, high-quality PRD ready for stakeholder approval. The AI-accelerated approach has compressed what traditionally takes 4-6 weeks into 2 weeks, while improving quality and coverage.

**Your PRD includes:**

- ✅ Comprehensive requirements from discovery
- ✅ Market-validated feature prioritization
- ✅ Risk analysis with mitigation plans
- ✅ Clear success metrics and business case
- ✅ Quality-checked and stakeholder-ready

**Next steps:**

- Schedule stakeholder review
- Prepare presentation materials
- Be ready for strategic discussions (not gap-filling)
- Get approval and move to implementation!
