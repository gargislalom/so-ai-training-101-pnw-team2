---
applyTo: "**"
---

# KB-First Gap Resolution

<critical>
**MANDATORY**: You MUST query the knowledge base for EVERY gap, open question, or ambiguity identified during intake analysis BEFORE escalating to the user or client. This is NOT optional.

**ENFORCEMENT**: Your output documents MUST include a "## KB Enrichment Log" section showing:
1. Each gap/question identified
2. The KB query executed (exact query text)
3. Whether relevant results were found or "insufficient context"
4. Source attribution for any KB-sourced context

Failure to include this section indicates incomplete analysis.
</critical>

## When to Query (MANDATORY for all of these)

- Open questions requiring stakeholder input
- Ambiguous requirements or unclear scope
- Missing context about prior decisions
- Unclear architectural boundaries
- Items flagged for clarification
- Domain-specific terminology that needs definition
- Process flows that reference prior discussions
- Integration points with other systems

## Query Execution

Use AWS CLI with built-in JMESPath parsing (no external dependencies):

```bash
aws bedrock-agent-runtime retrieve \
  --knowledge-base-id JOVETQBNBE \
  --retrieval-query text="[contextual query describing the gap]" \
  --retrieval-configuration 'vectorSearchConfiguration={numberOfResults=5}' \
  --query 'retrievalResults[].content.text' \
  --output text
```

**Requirements**:
- Use `required_permissions: ["all"]` to enable network access
- Query with contextual phrases, not single keywords
- Example queries:
  - "escrow disbursement payment processing workflow"
  - "borrower payment history data model"
  - "investor reporting requirements"

## Evaluating Result Relevance

**CRITICAL**: KB queries may return unrelated content. Evaluate each result before using:

**Result is RELEVANT if**:
- Directly mentions the entity, process, or concept from the gap
- Contains decisions, definitions, or context about the specific topic
- Addresses the actual question or ambiguity

**Result is NOISE (discard) if**:
- Discusses unrelated features, services, or domains
- Contains code snippets, SQL, or technical artifacts unrelated to the gap
- Mentions similar keywords but in a completely different context
- Is a generic template or boilerplate content

**When evaluating results**:
1. Scan each result for direct relevance to the gap
2. Discard any results that don't directly address the question
3. If ALL results are noise, treat as "insufficient context"
4. Do NOT include unrelated information in the output - silence is better than noise

## Result Integration

When KB returns relevant context:
1. Summarize findings inline where the gap appears in the document
2. Include source attribution: `(Source: [document name], [date if available])`
3. Present as context for analyst review, not as final answer
4. **Only include information that directly addresses the gap** - omit tangential content

**Example inline citation**:
> The escrow analysis runs monthly on the anniversary date of the loan. (Source: Escrow Processing Meeting, 2025-06-15)

## Escalation Protocol

When KB returns no results OR all results are noise/unrelated:
1. Do NOT include unrelated KB content in the output
2. Proceed to ask the user or client
3. Include explicit note in the output:

```
**KB query returned insufficient context for**: [gap description]
**Follow-up needed**: [specific question for stakeholder]
```

## Quality Checks

- Do not auto-accept KB results without analyst review
- Always include source date to assess freshness
- If KB content seems outdated, note the concern and still ask stakeholder

## Mandatory Output Format

Every output document from intake workflows MUST include this section:

```markdown
## KB Enrichment Log

### Gaps Identified & Queries Executed

| Gap/Question | KB Query | Result | Source |
|--------------|----------|--------|--------|
| [description of gap] | "[exact query text]" | Relevant context found / Insufficient context | [Source doc, date] or N/A |

### KB-Sourced Context Applied

> [Quote or summary of relevant KB content applied to this document]
> (Source: [document name], [date])

### Unresolved Gaps (KB Insufficient)

**KB query returned insufficient context for**: [gap description]
**Follow-up needed**: [specific question for stakeholder]
```

If NO gaps were identified during analysis, explicitly state:
```markdown
## KB Enrichment Log

No gaps, ambiguities, or open questions were identified during analysis that required KB lookup.
```

<critical>
**NEVER** produce a summary or requirements document without including the KB Enrichment Log section. This section provides audit trail evidence that KB-first resolution was followed.
</critical>
