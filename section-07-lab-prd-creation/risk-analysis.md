# Risk Analysis with AI


## Why Risk Analysis Matters

Risk analysis separates good PRDs from great ones. A comprehensive risk section:

- **Builds stakeholder confidence**: Shows you've thought through what could go wrong
- **Enables proactive mitigation**: Address issues before they become blockers
- **Sets realistic expectations**: Prevents surprises that erode trust
- **Informs prioritization**: High-risk items might need earlier validation

## The AI Advantage

AI acts as a "pattern matcher across thousands of projects." Most Solution Owners have deep experience in some domains but not all. AI helps you think like someone who's seen every failure mode before - identifying risks you might not anticipate because you haven't personally encountered them.

## Use Case 1: Comprehensive Risk Identification

### Generate a Complete Risk Register

```{.markdown}
**Example Prompt: Initial Risk Identification**

I'm developing a customer service chatbot for a healthcare/medical 
device company with these characteristics:

**Project Profile:**
- Azure Foundry AI with SharePoint integration
- Handles customer inquiries for orthopedic medical devices
- Regulated industry (FDA oversight, HIPAA compliance)
- Mix of technical troubleshooting and administrative support
- Pilot with orthopedic product line, potential expansion to other lines
- 3-month implementation timeline
- Small team (1 SO, 2 developers, 1 designer)

Identify comprehensive risks across these categories:

**Technical Risks:**
- Architecture, integration, performance, scalability

**Organizational Risks:**
- Adoption, change management, resources, stakeholder alignment

**Regulatory/Compliance Risks:**
- FDA requirements, HIPAA, audit requirements

**Data/Security Risks:**
- Data privacy, access control, information leakage

**Vendor/Dependency Risks:**
- Azure service dependencies, third-party integrations

**Timeline/Budget Risks:**
- Scope creep, resource availability, unexpected complexity

For each risk:
- Describe the specific risk
- Rate likelihood (High/Medium/Low)
- Rate impact (High/Medium/Low)
- Provide brief rationale for ratings

Format as a structured risk register.
```

**Expected Output:**

| Risk ID | Risk Description | Category | Likelihood | Impact | Rationale |
|---------|-----------------|----------|------------|--------|-----------|
| R001 | SharePoint content is outdated/inconsistent | Technical | High | High | No content governance currently in place |
| R002 | Users don't trust AI responses | Organizational | Medium | High | Previous AI project had mixed reception |

**Value**: Comprehensive coverage beyond what personal experience might surface. AI draws on patterns from similar projects across industries.

### Output for PRD:
- **Risk Register**: Complete catalog with ratings
- **Risk Heat Map**: Visual prioritization
- **Top 5-10 Critical Risks**: Focus areas for mitigation planning

## Use Case 2: Domain-Specific Risk Deep Dives

### Healthcare/Regulated Industry Risks

```{.markdown}
**Example Prompt: Regulatory Risk Analysis**

For AI chatbots in medical device customer service, deep dive into 
regulatory and compliance risks:

**FDA Compliance:**
- What are FDA requirements for AI in customer service for medical devices?
- How do companies handle liability when AI provides product information?
- What documentation and validation requirements typically apply?
- Are there restrictions on what AI can/cannot advise on?

**Quality Systems:**
- How does this fit into QMS (Quality Management System)?
- What complaint handling requirements affect chatbot design?
- How are adverse events or product issues escalated?

**Audit Requirements:**
- What records must be maintained?
- How long must conversation logs be retained?
- What audit trail capabilities are required?

**Common Pitfalls:**
- What regulatory mistakes do companies commonly make?
- What are early warning signs of compliance issues?
- How can we design for compliance from the start?

Provide specific, actionable guidance with examples of what works 
and what doesn't.
```

**Expected Output:**
- Specific compliance requirements
- Design constraints for regulatory compliance
- Documentation requirements
- Audit trail specifications
- Pitfall prevention strategies

### Technology Stack Risks

```{.markdown}
**Example Prompt: Azure/Technical Risk Analysis**

For Azure Foundry AI implementations with SharePoint integration, 
identify:

**Azure Service Risks:**
- Common performance or scaling issues
- Azure service limits that might constrain the solution
- Azure OpenAI capacity and quota challenges
- Model deprecation or API changes
- Geographic restrictions or data residency concerns

**Integration Risks:**
- SharePoint API limitations or throttling
- Authentication/authorization complexities
- Data synchronization challenges
- Version compatibility issues

**Technical Debt Risks:**
- Quick fixes that create future problems
- Configuration choices that limit flexibility
- Hard-coded assumptions that break at scale

**Operational Risks:**
- Monitoring and alerting gaps
- Incident response preparedness
- Disaster recovery and business continuity
- Cost overruns from unexpected usage patterns

For each risk category, provide:
- Specific examples of what goes wrong
- Early detection methods
- Preventive measures
- Mitigation if it occurs
```

**Expected Output:**
- Technology-specific risk catalog
- Technical constraints and design considerations
- Monitoring and operational requirements
- Cost management strategies

### Output for PRD:
- **Technical Constraints Section**: Limitations to design around
- **Non-Functional Requirements**: Driven by risk mitigation
- **Operations Plan**: Monitoring, alerting, incident response

## Use Case 3: Learning from Failures

### Understand Common Failure Modes

```{.markdown}
**Example Prompt: Failure Mode Analysis**

What are the most common reasons customer service chatbot projects 
fail or underperform in healthcare/regulated industries?

Categorize failures:

**Technical Failures:**
- Architecture doesn't scale
- Performance degrades over time
- Integrations break or are unreliable
- AI responses are inaccurate or inconsistent

**Adoption Failures:**
- Users don't use the tool
- Users prefer human support
- Change management ineffective
- Training insufficient

**Business Failures:**
- Doesn't deliver expected ROI
- Solves wrong problem
- Business case assumptions were flawed
- Success metrics poorly chosen

**Organizational Failures:**
- Lack of stakeholder alignment
- No clear ownership or accountability
- Competing priorities derail project
- Budget or resources insufficient

For each failure mode:
- Why does it happen?
- What are the early warning signs?
- Could we be at risk for this?
- How do successful projects avoid it?

Provide specific, actionable insights.
```

**Expected Output:**
- Failure taxonomy
- Root cause analysis
- Early warning indicators
- Prevention strategies

### Develop Mitigation Strategies

```{.markdown}
**Example Prompt: Mitigation Planning**

For each of these high-priority failure modes:

[Paste specific failure modes most relevant to your project]

Develop mitigation strategies:

**Preventive Measures:**
- What can we do to reduce likelihood of this occurring?
- What requirements or design choices prevent this?
- What validation steps detect this early?

**Detective Controls:**
- How will we know if this is starting to happen?
- What metrics or signals indicate this risk?
- Who monitors and at what frequency?

**Corrective Actions:**
- If this risk materializes, what do we do?
- What's our response plan?
- What's the escalation path?

**Ownership:**
- Who is accountable for managing this risk?
- What resources do they need?
- What authority to make decisions?

Format as an action-oriented mitigation plan, not just descriptions.
```

**Expected Output:**
- Prevention strategies for each major risk
- Monitoring and detection approach
- Response and recovery plans
- Clear ownership assignments

### Output for PRD:
- **Risk Mitigation Matrix**: Risk → Owner → Strategy → Metrics
- **Control Framework**: How we manage risk proactively
- **Incident Response Plan**: What happens when things go wrong

## Use Case 4: Stakeholder-Specific Risks

### Identify Organizational Dynamics Risks

Based on what you learned in discovery about stakeholder dynamics, use AI to identify organizational risks.

```{.markdown}
**Example Prompt: Organizational Risk Assessment**

Based on these stakeholder dynamics from discovery:

**What We Learned:**
- Customer Service has limited technical resources and relies heavily 
  on IT
- IT innovation team is separate from IT operations (different 
  priorities)
- Compliance team hasn't been engaged yet but has veto power
- Previous AI projects had mixed reception - some saw as threat to jobs
- Leadership is enthusiastic but hasn't allocated dedicated resources
- Content ownership is unclear - multiple teams contribute to 
  SharePoint

What organizational risks should we plan for?

Include risks around:
- Stakeholder alignment and buy-in
- Decision-making bottlenecks or conflicts
- Resource availability and commitment
- Change resistance or fear
- Competing priorities pulling resources away
- Unclear ownership and accountability
- Political dynamics or turf battles

For each risk:
- Why is this a problem?
- What's the worst-case scenario?
- How can we mitigate proactively?
- What early signs indicate this is becoming an issue?
```

**Expected Output:**
- Organizational risk catalog
- Stakeholder management strategies
- Governance recommendations
- Communication plans

### Output for PRD:
- **Stakeholder Engagement Strategy**: Who, when, what
- **Governance Model**: Decision rights and accountability
- **Change Management Plan**: Addressing resistance
- **Resource Plan**: Commitment secured

## Use Case 5: Risk-Driven Requirements

### Connect Risks Back to Requirements

Risks often reveal missing requirements. Use AI to identify gaps.

```{.markdown}
**Example Prompt: Risk-Based Requirement Gap Analysis**

Here are our top risks:

[List top 10 risks with descriptions]

And here are our current requirements:

[Paste requirements summary]

Identify missing requirements that would mitigate these risks:

**Examples:**
- If there's a content quality risk, do we have requirements for 
  content review workflows?
- If there's an adoption risk, do we have requirements for training 
  and change management?
- If there's a compliance risk, do we have requirements for audit 
  logging?
- If there's a performance risk, do we have requirements for load 
  testing and monitoring?

For each gap:
- What requirement is missing?
- Which risk does it address?
- How critical is it (must-have vs. should-have)?
- Where in the PRD should it be added?

This creates a feedback loop: Discovery → Risk Analysis → Refined 
Requirements.
```

**Expected Output:**
- Missing requirements identified
- Risk-to-requirement mapping
- Priority for adding each requirement
- PRD section assignments

### Validate Existing Requirements Against Risks

```{.markdown}
**Example Prompt: Requirement Risk Validation**

Review these requirements against identified risks:

**Requirements:**
[Paste requirements]

**Risks:**
[Paste risks]

Check:

1. Do any requirements introduce NEW risks not yet identified?
2. Are requirements specific enough to actually mitigate the risks 
   they're intended to address?
3. Are there conflicting requirements that create risk?
4. Are acceptance criteria sufficient to verify risk mitigation?

Identify issues and suggest refinements.
```

**Expected Output:**
- New risks introduced by requirements
- Requirement refinements for better risk mitigation
- Conflict resolution recommendations

### Output for PRD:
- **Updated Requirements Section**: With risk mitigation built in
- **Acceptance Criteria**: That validate risk controls
- **Testing Plan**: That validates risk mitigation

## Use Case 6: Risk Prioritization & Communication

### Prioritize for Action

```{.markdown}
**Example Prompt: Risk Prioritization**

Here are all the risks we've identified:

[Paste comprehensive risk list with likelihood and impact ratings]

Help me prioritize by:

**Immediate Action Required (Pre-Project):**
- Which risks must be addressed before project kickoff?
- What decisions need to be made now?
- What validation must occur before proceeding?

**Active Management (During Project):**
- Which risks require mitigation plans and active monitoring during 
  execution?
- What can be handled through normal project management?

**Monitor Only (Lower Priority):**
- Which risks are acceptable to monitor without active mitigation?
- What's the trigger for escalating these?

**Executive Escalation Required:**
- Which risks require executive stakeholder decisions?
- What decisions specifically? (Accept risk, allocate more resources, 
  change scope, etc.)

Organize by urgency and provide rationale.
```

**Expected Output:**
- Risk priority tiers
- Action requirements per tier
- Decision points requiring escalation
- Timeline for risk management activities

### Tailor Communication by Audience

```{.markdown}
**Example Prompt: Risk Communication Strategy**

We need to communicate risks to different audiences. Help me tailor 
the message:

**For Executive Sponsor:**
- Top 3-5 risks only
- Business impact focus
- Decision/trade-off framing
- What format (summary slide, talking points)?

**For Project Team:**
- Full risk register
- Mitigation plan details
- Monitoring responsibilities
- What format (detailed document, workshop discussion)?

**For Steering Committee:**
- Risks requiring policy decisions or resource allocation
- Cross-functional coordination needs
- Escalation criteria
- What format (dashboard, quarterly review)?

For each audience, provide:
- Key messages
- Level of detail
- Format recommendations
- Frequency of updates
```

**Expected Output:**
- Executive risk summary (1-page)
- Detailed team risk register
- Steering committee dashboard
- Communication calendar

### Output for PRD:
- **Executive Summary Risk Section**: Top priorities for leaders
- **Detailed Risk Appendix**: Complete register for project team
- **Risk Dashboard**: Status tracking mechanism
- **Decision Log**: Decisions made about risk acceptance/mitigation

## The Iterative Risk Assessment Pattern

**Workflow to Present in Your Deck:**

1. **Initial Risk Brainstorm** (30 min with AI)
   - Generate comprehensive risk list
   - Get domain-specific insights

2. **Stakeholder Validation** (1-2 days)
   - Review with technical experts
   - Validate with domain specialists
   - Confirm organizational risks with sponsors

3. **Deep Dive on Top Risks** (2-3 days)
   - Research mitigation strategies
   - Develop specific action plans
   - Assign ownership

4. **Integration into PRD** (1 day)
   - Update requirements based on risks
   - Add risk section with mitigation plans
   - Connect to success metrics

5. **Ongoing Management** (throughout project)
   - Monitor risk indicators
   - Update mitigation status
   - Escalate emerging risks

## Real-World Example: Healthcare Company Chatbot

**Show this progression in your deck:**

### Initial Stakeholder Concerns (3-4 risks mentioned):
- "We're worried about content being out of date"
- "What if users don't trust the AI?"
- "How do we stay compliant with FDA regulations?"

### AI-Expanded Risk Register (15+ risks identified):
- Content quality and governance
- User adoption and trust
- FDA compliance and liability
- HIPAA and data privacy
- SharePoint integration performance
- Azure capacity and costs
- Staff training and change management
- Unclear content ownership
- Competing IT priorities
- Incident response readiness
- [5 more...]

### Top 5 Risks with Mitigation (concrete action):
1. **Content Quality Risk** → Content governance requirement + weekly review process
2. **Compliance Risk** → Audit logging requirement + compliance review gate
3. **Adoption Risk** → Phased rollout requirement + training program
4. **Integration Risk** → POC validation requirement + fallback design
5. **Resource Risk** → Dedicated content owner requirement + SLA with IT

### Requirements Driven by Risks:
- Content review workflow (addresses R001)
- Comprehensive audit logging (addresses R003)
- User training program (addresses R007)
- Performance monitoring (addresses R005)

**This shows the tangible value**: Here's what we knew to worry about vs. what AI helped us not miss vs. how it shaped our requirements.

## Workflow Summary

**Before AI:**
- Risk analysis based on personal experience only
- Easy to miss domain-specific risks
- Time-consuming to research mitigation strategies
- Risk register feels like compliance exercise

**With AI:**
- Comprehensive coverage drawing on thousands of projects
- Domain expertise accessible even in unfamiliar areas
- Rapid mitigation strategy development
- Risk analysis becomes strategic planning tool

**Result**: Proactive risk management that builds stakeholder confidence and prevents surprises.

## Next Steps

With comprehensive risk analysis complete, move to [Refinement & Quality Checks](refinement.md) to ensure your PRD is complete, consistent, and ready for stakeholder approval.
