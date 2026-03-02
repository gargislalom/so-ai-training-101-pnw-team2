## Lab Exercise: Prompting Guide for Epic and Story Assets

### Purpose
- Provide a repeatable approach for generating epic and story templates (plus completed artifacts) from any product requirements source.
- Keep prompts modular so teams can swap in new domains, compliance regimes, or technology stacks without rewriting the whole instruction set.

### Core Inputs
- Primary source: the current specification (PRD/BRD/vision brief). Reference it explicitly in prompts using its workspace path, e.g., `<SOURCE_DOC_PATH>`.
- Supporting artifacts: existing epics and stories (if any) for tone, formatting, and terminology alignment.

---

## Building an Epic Template Prompt
1. **Clarify scope**: name the program/initiative, highlight domain or compliance needs (e.g., HIPAA, PCI-DSS, ISO 27001), and mention the core tech stack or platforms.
2. **Enumerate sections**: role/context, problem statement, success metrics, functional vs. non-functional scope, risks, dependencies, and acceptance checkpoints.
3. **Call out formatting**: request markdown headings, numbered lists, and tables for requirements to enforce consistency.
4. **Guardrails**: instruct the model to cite or reference the source document and avoid prohibited statements (e.g., no clinical advice, no roadmap commitments).
5. **Add a summary block**: require a 2-3 sentence human-readable synopsis so stakeholders can skim the epic quickly.

**Sample prompt**
```
You are drafting an epic template for the initiative described in "<SOURCE_DOC_PATH>".
Create a reusable markdown template with these sections: Executive Summary (2-3 sentence plain-language recap), Overview, User Value, Scope (in/out), Functional Requirements table, Non-Functional Requirements table, Dependencies, Risks, Metrics, Open Questions, and Audit/Compliance Notes. Leave clear placeholder text (<fill me>) wherever project-specific entries belong and remind the author to cite source material.
```

---

## Building a Story Template Prompt
1. **Tie back to epics**: include placeholders for epic link, feature area, and any regulatory or policy references.
2. **Structure**: title, story summary (2 sentences), persona, problem, desired outcome, acceptance criteria (Gherkin/table), non-functional checks, telemetry plan, and rollout/rollback notes.
3. **Traceability**: add slots for document citations, data sources, and audit logging expectations.
4. **Synopsis requirement**: ensure every story starts with a concise, human-readable summary capturing who needs what and why.

**Sample prompt**
```
Generate a markdown user story template aligned to the program defined in "<SOURCE_DOC_PATH>". Include sections for: Title, Epic Link, Persona, Story Summary (2 sentences), Problem, Desired Outcome, Acceptance Criteria (Gherkin table), Non-Functional/Compliance Notes, Telemetry & Reporting, Dependencies, Risks & Mitigations, Rollout/Validation Checklist, and Source References. Add reminders to cite the originating document or repository when instantiating the story.
```

---

## Authoring Epics from the Source Document
1. **Select a theme**: map epics to major sections or capability areas in the source document (e.g., Retrieval, Safety, Integrations, Experience).
2. **Extract problems and goals**: reuse the metrics and business outcomes already defined (throughput targets, SLAs, compliance thresholds).
3. **List functional scope**: capture the relevant requirement bullets from the spec and separate what is explicitly out of scope.
4. **Highlight integrations or dependencies**: note key systems, APIs, data sources, or partner teams.
5. **Capture risks**: mirror the spec’s risk tables or assumptions to preserve traceability.

**Sample prompt**
```
Using "<SOURCE_DOC_PATH>", draft the <EPIC_NAME> epic. Summarize the problem and target outcomes using the metrics provided in the document. Detail functional scope (cite the numbered requirements) and non-functional expectations (latency, uptime, compliance). Include sections for Overview, Users, Scope, Requirements, Success Metrics, Risks/Mitigations, Dependencies, and Open Questions. Close with references back to the source document.
```

---

## Authoring Stories from the Source Document
1. **Choose persona + scenario**: pull directly from persona descriptions or user journeys in the spec.
2. **Ground functionality**: tie the story to specific requirements, systems, or datasets mentioned.
3. **Include compliance/safety**: reiterate any refusal behavior, audit logging, or privacy constraints relevant to the story.
4. **Define measurable acceptance criteria**: borrow concrete targets (response time, accuracy, retention period) from the spec so testing stays objective.

**Sample prompt**
```
Create a detailed user story for "<STORY_FOCUS>" based on "<SOURCE_DOC_PATH>". Identify the persona, describe the trigger scenario, and outline the desired outcome. Provide acceptance criteria covering functionality, quality/performance, and compliance requirements cited in the document. Include sections for Summary, Problem, Desired Outcome, Acceptance Criteria (Gherkin), Non-Functional/Compliance Notes, Telemetry, Dependencies, Risks, and Rollout checklist with source citations.
```

---

## Prompting Tips
- Reference full workspace paths (replace `<SOURCE_DOC_PATH>` with the actual file) so the model grounds answers in the right material.
- Ask for numbered steps, tables, and callouts to keep artifacts uniform across authors.
- Remind the model to maintain citations or placeholders pointing back to the originating documents or knowledge bases.
- When chaining prompts (template → epic → story), feed the previous output back into the next request to preserve structure and terminology.

---

## Safe Regeneration When Context Changes
- **Version control inputs**: note which source version (commit hash/date) informed the prompt so regenerated artifacts can be diffed easily.
- **Call out deltas**: specify exactly what changed (e.g., “Payment API now includes tokenized cards”) so the model updates only relevant sections.
- **Protect manual edits**: instruct the model to refresh targeted sections (“update Success Metrics with latest KPIs; leave Risks as-is”) to avoid overwriting curated content.
- **Revalidate summaries**: whenever underlying context changes, regenerate the human-readable summary first so reviewers can quickly spot mismatches before deeper edits.
