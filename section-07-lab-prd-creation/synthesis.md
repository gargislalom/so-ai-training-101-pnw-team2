# The Synthesis Phase


## From Discovery to Documentation

After discovery, you're sitting on a pile of notes, transcripts, and insights. The synthesis phase transforms this raw material into structured PRD content. This is where AI truly shines - turning messy inputs into clear, organized requirements.

## The Challenge

Discovery typically produces:
- Meeting notes from 5-10 stakeholder conversations
- Scattered requirements across different formats
- Conflicting priorities and opinions
- Implied needs that weren't explicitly stated
- Technical jargon mixed with business language

**Your goal**: Create a single, coherent document that all stakeholders can understand and approve.

## Step 1: Upload and Organize Discovery Materials

### Gather Your Sources

Before starting synthesis, collect:
- Meeting notes and transcripts from all stakeholder conversations
- Existing documentation (current state processes, technical specs)
- Competitive research or market insights
- Internal reference materials (like Azure Foundry patterns)
- Any artifacts or examples shared by stakeholders

```{.markdown}
**Example Prompt: Initial Organization**

I'm creating a PRD for a customer service chatbot for a healthcare 
company. I have the following discovery materials:

- Interview notes from Customer Service Director (focus: operational 
  needs, metrics)
- Interview notes from IT/AI Innovation team (focus: technical 
  architecture, Azure capabilities)
- Interview notes from Compliance Officer (focus: regulatory 
  requirements)
- Existing Azure Foundry reference architectures
- Competitor product documentation

Please help me organize these into a structured outline with these 
sections:
1. Executive Summary
2. Business Objectives
3. User Personas and Use Cases  
4. Functional Requirements
5. Non-Functional Requirements
6. Technical Architecture
7. Success Metrics
8. Risks and Mitigation

For each section, indicate which source materials are most relevant.
```

**Expected Output:**
- Content mapping (which sources inform which sections)
- Initial outline with placeholders
- Identification of overlapping information
- Gaps that need additional research

## Step 2: Extract and Structure Requirements

### Transform Conversations into Requirements

Requirements are scattered across conversations, sometimes contradictory, often vague. AI helps you extract and organize them systematically.

```{.markdown}
**Example Prompt: Requirement Extraction**

Review these stakeholder interview notes:

[Paste meeting notes]

Extract all requirements mentioned. For each requirement:
- Categorize as Functional, Non-Functional, Business, or Technical
- Assign priority level (Must-Have, Should-Have, Nice-to-Have)
- Note which stakeholder mentioned it
- Identify any constraints or dependencies mentioned
- Flag if the requirement is vague or needs clarification

Format as a structured table.
```

**Expected Output:**

| Requirement | Category | Priority | Source | Dependencies | Notes |
|------------|----------|----------|--------|--------------|-------|
| Respond to customer queries within 2 seconds | Non-Functional | Must-Have | CS Director | Azure capacity | Need to define "query" scope |
| Search SharePoint documents | Functional | Must-Have | IT Team | SharePoint access | Document permissions? |

### Identify Conflicts and Ambiguities

```{.markdown}
**Example Prompt: Conflict Analysis**

Compare these extracted requirements:

[Paste requirement list from multiple stakeholders]

Identify:
1. Conflicting requirements across stakeholders (e.g., one wants 
   feature X, another says it's out of scope)
2. Ambiguous requirements that could be interpreted multiple ways
3. Implied requirements that weren't explicitly stated but are 
   necessary for the solution to work
4. Missing requirements based on standard patterns for this type 
   of project

For each issue, suggest:
- Why it's a problem
- Questions to ask to resolve it
- Potential impact if not addressed
```

**Expected Output:**
- Conflict matrix
- Ambiguity flags with clarifying questions
- Implied requirements to validate
- Priority order for resolution

## Step 3: Develop Key PRD Sections

### User Personas

Transform stakeholder descriptions into actionable personas.

```{.markdown}
**Example Prompt: Create User Personas**

Based on these stakeholder interviews describing customer service 
workflows:

[Paste relevant excerpts about users]

Create 2-3 detailed user personas for this customer service chatbot:

For each persona include:
- Role and responsibilities
- Current pain points and frustrations
- Goals and motivations
- Technical proficiency level
- Success criteria (what would make them love this tool)
- Typical use scenarios
- Quote that captures their perspective

Make personas realistic and specific, not generic.
```

**Expected Output:**
- 2-3 detailed personas (e.g., "Sarah - Experienced Support Agent", "Mike - New Hire", "Lisa - Escalation Specialist")
- Each with specific pain points tied to business objectives
- Clear success criteria per persona

### Use Cases and User Stories

```{.markdown}
**Example Prompt: Generate Use Cases**

Based on these functional requirements and user personas:

**Requirements:**
[Paste key functional requirements]

**Personas:**
[Paste persona summaries]

Generate the top 8-10 use cases for this customer service chatbot.

For each use case, provide:
- Title and unique ID
- Primary actor (which persona)
- Preconditions (what must be true to start)
- Main flow (step-by-step happy path)
- Alternative flows (variations or exceptions)
- Expected outcome
- Success criteria

Prioritize use cases that address the most common or highest-value 
scenarios mentioned in discovery.
```

**Expected Output:**
- Prioritized use case list
- Detailed flows for each
- Clear success criteria
- Coverage map (which requirements each use case addresses)

### Success Metrics

```{.markdown}
**Example Prompt: Define Success Metrics**

Based on these business objectives:

[Paste business objectives from discovery]

And these stakeholder priorities:
- Customer Service Director wants to reduce support costs by 30%
- IT wants high system reliability and performance
- Compliance wants audit trail and regulatory compliance
- End users want faster query resolution

Propose specific, measurable success metrics including:

**North Star Metric** (single most important measure of success)

**Leading Indicators** (early signals that predict success):
- What to measure
- Target value
- How frequently to measure

**Operational Metrics**:
- System performance and reliability
- User adoption and satisfaction
- Cost and efficiency
- Quality and compliance

For each metric:
- Define precisely what's measured
- Provide baseline (if available) and target
- Specify measurement method and frequency
- Note who owns the metric
```

**Expected Output:**
- Comprehensive metrics framework
- Clear targets and baselines
- Measurement plan
- Ownership assignments

## Step 4: Fill Knowledge Gaps

### When You Need More Information

As you draft sections, you'll identify areas where you need additional context or validation.

```{.markdown}
**Example Prompt: Research Knowledge Gaps**

I'm working on the technical architecture section for a healthcare 
customer service chatbot. I need more information about:

1. Industry standard response time SLAs for healthcare support chatbots
2. Typical deflection rates for AI chatbots in regulated industries
3. Azure OpenAI capacity planning for expected load of 10,000 
   queries/day
4. SharePoint search performance with document libraries of 50,000+ 
   documents

For each topic, provide:
- Best practices or standards
- Typical ranges or benchmarks
- Key considerations for a healthcare/regulated environment
- Sources or references for validation
```

**Expected Output:**
- Research findings for each gap
- Benchmarks and standards
- Considerations specific to your domain
- References for stakeholder validation

## Step 5: Create Comprehensive Section Drafts

### Technical Architecture

```{.markdown}
**Example Prompt: Draft Technical Architecture**

Create a technical architecture section for a PRD based on:

**Requirements:**
[Paste technical and non-functional requirements]

**Constraints:**
- Must use Azure Foundry AI services
- Must integrate with SharePoint for knowledge base
- Must comply with HIPAA and FDA regulations
- Must support 10,000 queries/day at launch, scale to 50,000
- Response time under 2 seconds for 95% of queries

**Available Patterns:**
- Existing Azure Foundry customer service agent patterns
- RAG (Retrieval Augmented Generation) architecture
- Azure OpenAI with GPT-4

Include:
1. High-level architecture diagram description
2. Component breakdown (UI, API, LLM, knowledge base, etc.)
3. Data flow for typical query
4. Integration points
5. Security and compliance controls
6. Scalability approach
7. Monitoring and observability

Write for both technical and business audiences.
```

**Expected Output:**
- Complete technical architecture section
- Clear component descriptions
- Data flow documentation
- Scalability and security considerations

### Implementation Approach

```{.markdown}
**Example Prompt: Implementation Approach**

Based on this project scope:
[Paste project summary]

And these constraints:
- Timeline: 3-month pilot for orthopedic products
- Budget: [if known]
- Team: 1 Solution Owner, 2 developers, 1 designer
- Risk tolerance: Low (healthcare/regulated environment)

Recommend an implementation approach covering:

**Phasing Strategy:**
- MVP scope vs. future phases
- Pilot rollout plan
- Validation gates between phases

**Development Approach:**
- Agile sprint structure recommendation
- Key milestones and deliverables
- Testing and validation strategy

**Risk Mitigation:**
- What to validate early
- Proof of concept recommendations
- Fallback options if key assumptions fail

**Change Management:**
- User training approach
- Communication plan
- Success monitoring

Provide specific, actionable recommendations.
```

**Expected Output:**
- Phased implementation plan
- Development methodology
- Key decision points
- Risk mitigation built into the approach

## The Iterative Flow

**Key Teaching Point**: This isn't linear. You'll cycle through:

1. **Draft section with AI** → Initial content based on discovery
2. **Review and identify gaps** → What's missing or unclear?
3. **Research or validate** → Fill gaps with AI research or stakeholder check-ins
4. **Refine section** → Improve based on new information
5. **Move to next section** → Repeat process

AI makes each cycle faster, but critical thinking and validation are still essential.

## Connecting Everything Together

### Ensure Traceability

```{.markdown}
**Example Prompt: Verify Traceability**

Review these PRD sections for traceability:

**Business Objectives:**
[Paste objectives]

**Requirements:**
[Paste requirements]

**Success Metrics:**
[Paste metrics]

Create a traceability matrix showing:
- Which requirements support which business objectives
- Which success metrics measure which objectives
- Any requirements that don't clearly trace to business value
- Any objectives that lack supporting requirements or metrics

Identify gaps or disconnects.
```

**Expected Output:**
- Traceability matrix
- Gap analysis
- Recommendations for alignment

## Common Pitfalls to Avoid

1. **Taking AI output as final**: Always review and validate
2. **Forgetting stakeholder voice**: Ensure requirements reflect actual needs, not AI interpretation
3. **Losing the narrative**: PRD should tell a coherent story, not just list requirements
4. **Over-relying on templates**: Adapt to your specific project context

## Workflow Summary

**Traditional Approach:**
- Days to manually organize notes
- Easy to miss connections or conflicts
- Inconsistent structure across sections
- Multiple drafts to get it right

**With AI:**
- Hours to extract and structure requirements
- Systematic conflict detection
- Consistent, comprehensive structure
- First draft is much closer to final

**Result**: A solid PRD foundation in days instead of weeks.

## Next Steps

With your PRD structured and initial content drafted, move to:
- [Market & Competitive Analysis](market-analysis.md) to validate and enrich your approach
- [Risk Analysis](risk-analysis.md) to identify and mitigate potential issues
