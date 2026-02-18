# Discovery Acceleration with AI

## Why Discovery Matters

Discovery is where you build the foundation for your PRD. The quality of your requirements, the accuracy of your risk assessment, and the feasibility of your solution all depend on effective discovery. AI can help you:

- Prepare more thoroughly for stakeholder conversations
- Ask better questions informed by domain expertise
- Synthesize findings in real-time
- Identify gaps before they become problems

## Phase 1: Internal Discovery (Before Client Conversations)

### Check Internal Assets First

Before jumping into external research, understand what your organization has already built or learned.

**Key Questions:**
- What has Slalom already built in this space?
- What patterns exist in our practice areas?
- Who at Slalom has done similar work?

```{.markdown}
**Example Prompt: Preparing for Internal Conversations**

I'm about to talk to our team implementing Azure Foundry for customer 
service in the EU. What questions should I ask to inform requirements 
gathering for a similar US-based medical device project?

Focus on:
- What's worked well vs. challenges encountered
- Reusable components and patterns
- Technical gotchas or constraints
- Realistic timelines and effort estimates
```

**Value**: Go into client meetings more confident, ask better questions, provide more accurate estimates.

## Phase 2: Domain Research & Context Building

### Understanding the Business Domain

Before stakeholder conversations, use AI to quickly build domain knowledge.

```{.markdown}
**Example Prompt: Domain Research**

I'm meeting with the Customer Service Director at a medical device 
company to discuss requirements for an AI chatbot. 

Please help me understand:
1. Common pain points in medical device customer service
2. Regulatory considerations (FDA, quality systems, complaint handling)
3. Typical customer support scenarios for orthopedic products
4. Industry-specific compliance requirements

Provide a concise overview that will help me ask informed questions.
```

**Expected Output:**
- Domain-specific pain points
- Regulatory landscape overview
- Common workflows and processes
- Industry terminology and concepts

### Generating Stakeholder-Specific Interview Guides

Create targeted question sets for different stakeholder types.

```{.markdown}
**Example Prompt: IT/Technical Team Interview Guide**

I'm meeting with an IT team working on AI innovation at a healthcare 
company. They're considering an Azure-based customer service chatbot 
with SharePoint integration.

Generate an interview guide covering:

**Technical Landscape:**
- Current Azure services and AI/ML workloads
- Azure OpenAI deployment status
- SharePoint structure and content management
- Security and compliance requirements

**AI Maturity & Lessons Learned:**
- Existing AI initiatives and outcomes
- Reusable patterns or frameworks
- User adoption challenges
- Organizational dynamics

**Project Context:**
- What's driving interest in this chatbot
- Scope considerations (internal, customer-facing, or both)
- Timeline and resource constraints
- Success criteria

Format as open-ended questions that encourage detailed responses.
```

```{.markdown}
**Example Prompt: Business Stakeholder Interview Guide**

I'm meeting with Customer Service Leadership at a healthcare company 
about implementing an AI chatbot.

Generate an interview guide covering:

**Current State:**
- Pain points in current support processes
- Volume and types of inquiries handled
- Existing tools and systems
- Team structure and responsibilities

**Goals & Success:**
- What would success look like
- Metrics they currently track
- Cost and efficiency goals
- Quality and customer satisfaction priorities

**Concerns & Constraints:**
- What worries them about AI adoption
- Change management considerations
- Integration with existing workflows
- Training and support needs

Include follow-up questions for common responses.
```

**Expected Output:**
- 15-25 targeted questions per stakeholder type
- Organized by theme
- Balance of open-ended and specific questions
- Follow-up prompts for deeper exploration

## Phase 3: During and After Stakeholder Conversations

### Real-Time Synthesis

Transform conversational notes into structured insights.

```{.markdown}
**Example Prompt: Extract Requirements from Notes**

Here are my notes from a stakeholder interview:

[Paste your meeting notes]

Please:
1. Extract all requirements mentioned (functional, non-functional, 
   business, technical)
2. Categorize each as Must-Have, Should-Have, or Nice-to-Have
3. Note which stakeholder mentioned each requirement
4. Identify any constraints or dependencies
5. Flag requirements that seem ambiguous or need clarification

Format as a structured list.
```

**Expected Output:**
- Categorized requirements list
- Priority levels assigned
- Source attribution
- Clarification questions

### Identify Conflicts Early

```{.markdown}
**Example Prompt: Identify Requirement Conflicts**

Based on these requirements from different stakeholders:

**From Customer Service Director:**
[List requirements]

**From IT Team:**
[List requirements]

**From Compliance Officer:**
[List requirements]

Please identify:
1. Conflicting requirements across stakeholders
2. Technical requirements that may conflict with business goals
3. Regulatory requirements that constrain the solution
4. Implied requirements that weren't explicitly stated but are necessary
5. Missing requirements based on this type of project

For each conflict, suggest questions to resolve it.
```

**Expected Output:**
- Conflict analysis
- Impact assessment
- Clarifying questions for next conversations

## Phase 4: Gap Identification

### Completeness Checking

Ensure you've covered all necessary areas before moving forward.

```{.markdown}
**Example Prompt: Gap Analysis**

I'm gathering requirements for a customer service chatbot for a 
healthcare company with Azure Foundry and SharePoint integration.

Here are the requirements gathered so far:
[Paste current requirements]

What critical areas haven't been adequately addressed? Consider:
- User authentication and authorization
- Data privacy and security
- Performance and scalability
- Error handling and escalation workflows
- Content management and updates
- Monitoring and analytics
- Training and change management
- Compliance and audit requirements

For each gap, provide specific questions to ask stakeholders.
```

**Expected Output:**
- List of missing requirement categories
- Specific gaps within covered areas
- Follow-up questions for stakeholders
- Priority level for addressing each gap

## Phase 5: Building Your PRD Foundation

### Creating the Initial Structure

Before writing the full PRD, organize your findings into a logical structure.

```{.markdown}
**Example Prompt: PRD Structure from Discovery**

Based on these discovery materials:
- [Summary of stakeholder conversations]
- [Key requirements identified]
- [Constraints and dependencies noted]

Create an outline for a comprehensive PRD with these sections:
1. Executive Summary
2. Business Objectives
3. User Personas and Use Cases
4. Functional Requirements
5. Non-Functional Requirements
6. Technical Architecture
7. Success Metrics
8. Risks and Mitigation
9. Timeline and Milestones

For each section, note what information I already have and what still 
needs to be gathered or validated.
```

**Expected Output:**
- Complete PRD outline
- Content mapping (what goes where)
- Gap identification by section
- Next steps for completion

## The Meta Question

End every stakeholder conversation with this powerful question:

> **"If you were in my shoes starting this discovery process, what's the one thing you'd make sure to understand or validate early that would save headaches later?"**

This often surfaces:
- Unwritten organizational rules
- Political dynamics
- Technical gotchas
- Past project failures and lessons learned

## Workflow Summary

**Before AI:**
- Generic questions based on personal experience
- Sequential information gathering
- Days to synthesize findings
- Easy to miss domain-specific considerations

**With AI:**
- Domain-informed, stakeholder-specific questions
- Real-time synthesis during discovery
- Immediate gap identification
- Comprehensive coverage across areas

**Result**: Faster, more thorough discovery that sets up the rest of the PRD for success.

## Next Steps

Once you've completed discovery, move to [The Synthesis Phase](synthesis.md) to transform your findings into structured PRD content.
