---
applyTo: "**"
---

# Story Point Estimation

Proxy estimation framework for sizing stories without an engineering team present. Based on relative sizing principles (Fowler, Cohn) adapted for solo analyst estimation through structured complexity dimensions.

## Foundational Principles

Story points measure **relative effort** - the combination of complexity, uncertainty, and volume of work compared to a baseline (Cohn). They are not hours or days. Fowler emphasizes that points only have meaning relative to each other; absolute values are arbitrary. This framework uses structured dimensions to produce consistent relative sizing across stories when a team isn't available for Planning Poker.

Points use the **modified Fibonacci scale**: 1, 2, 3, 5, 8, 13.

- **13** signals "too large" - the story should be decomposed before estimating (Fowler)
- Points represent **ranges**, not precision (Cohn) - a 5-point story means "somewhere between a 3 and an 8"

## Estimation Workflow

### Step 1: Establish Baselines

Before estimating any stories, identify **two reference stories** from the backlog:

- **Baseline-Small (2 points)**: A story with clear acceptance criteria, a single service boundary, no integrations, and a well-understood pattern (e.g., a CRUD endpoint with validation)
- **Baseline-Medium (5 points)**: A story with moderate acceptance criteria, one integration point, some business logic, and a known architectural pattern (e.g., an event consumer that triggers a workflow)

Document the chosen baselines at the top of the estimation output. All subsequent estimates are relative to these anchors.

### Step 2: Score Complexity Dimensions

For each story, evaluate these six dimensions. Each dimension scores 0 (none/trivial), 1 (moderate), or 2 (significant).

#### D1: Integration Surface

Measures external and third-party integration complexity.

| Score | Criteria |
|-------|----------|
| 0 | No integrations; operates within a single service boundary |
| 1 | One integration with a known internal service using established patterns (REST, SNS/SQS) |
| 2 | New third-party integration (vendor API, SFTP, etc.), multiple integrations, or non-standard protocol (TCP sockets, WebSocket, proprietary SDK) |

**Modifiers**: Add +1 if the integration requires a new adapter service. Add +1 if the third-party has no sandbox/test environment.

#### D2: Service Architecture

Measures infrastructure and platform engineering impact.

| Score | Criteria |
|-------|----------|
| 0 | Changes within an existing service, no new infrastructure |
| 1 | New CDK constructs within an existing service (new SQS queue, DynamoDB GSI, Step Function) |
| 2 | New service or adapter needs to be stood up (new repo, CDK stack, CI/CD pipeline, service discovery) |

#### D3: Data Complexity

Measures data model changes and cross-domain data concerns.

| Score | Criteria |
|-------|----------|
| 0 | Uses existing data model with no schema changes |
| 1 | New fields on existing entities, new GSI, or new SK patterns within existing table |
| 2 | New table/entity design, data migration required, or cross-service data contract changes requiring DE team coordination |

#### D4: Business Logic Density

Measures the volume and intricacy of domain rules.

| Score | Criteria |
|-------|----------|
| 0 | Straightforward CRUD or pass-through; minimal conditional logic |
| 1 | Moderate business rules (date calculations, validation chains, state transitions within an established state machine) |
| 2 | Complex domain logic (multi-step workflows, conditional branching across states, financial calculations, regulatory rules) |

#### D5: Async/Event Complexity

Measures event-driven architecture and asynchronous coordination.

| Score | Criteria |
|-------|----------|
| 0 | Synchronous request-response only |
| 1 | Publishes or consumes a single event type using existing SNS/SQS patterns |
| 2 | Multi-event choreography, saga/orchestration patterns, DLQ handling with retry strategies, or event ordering constraints |

#### D6: Uncertainty & Risk

Measures unknowns, open questions, and dependency risk.

| Score | Criteria |
|-------|----------|
| 0 | Clear acceptance criteria, no open questions, well-understood domain |
| 1 | Minor ambiguities or 1-2 open questions that likely resolve without scope change |
| 2 | Significant unknowns (design spike needed, vendor dependency, cross-team coordination required, regulatory interpretation pending) |

### Step 3: Map Score to Story Points

Sum the dimension scores (range: 0-12, or higher with modifiers) and map to story points:

| Total Score | Story Points | Characterization |
|-------------|-------------|------------------|
| 0-1 | 1 | Trivial - config change, copy update, single-field addition |
| 2-3 | 2 | Small - well-understood pattern, single service, clear scope |
| 4-5 | 3 | Medium-small - some integration or moderate business logic |
| 6-7 | 5 | Medium - integration + business logic, or new infrastructure |
| 8-9 | 8 | Large - multiple complexity dimensions active, cross-service |
| 10+ | 13 | Too large - recommend decomposition before estimating |

### Step 4: Apply Judgment Adjustments

After the mechanical scoring, apply these qualitative checks:

- **Triangulation** (Cohn): Compare the result to the two baselines and at least one other already-estimated story. Does the relative ordering feel right? A story scored as 5 should feel roughly 2-3x the effort of a 2-point baseline.
- **Frontend vs. Backend split**: If a story has both FE and BE work, estimate them as separate stories. Frontend-only stories with existing component patterns trend lower; novel UI patterns (new form types, complex state management) trend higher.
- **Testing weight**: Stories requiring integration or E2E tests beyond unit tests should not score below 3 unless the test infrastructure already exists.
- **Predecessor dependency**: If Story B can only start after Story A completes and Story A introduces patterns Story B reuses, Story B's score may drop by 1 point due to reduced uncertainty.

### Step 5: Flag Decomposition Candidates

Any story scoring **13 or higher** must be flagged for decomposition. Common split strategies:

- Separate the integration from the business logic
- Split read path from write path
- Extract the event publishing from the event consumption
- Separate the "happy path" from error handling and edge cases

## Output Format

Present estimates in this format per epic:

```markdown
### Estimation Baselines

- **2-point reference**: [Story ID] - [Brief description and why it's a 2]
- **5-point reference**: [Story ID] - [Brief description and why it's a 5]

### Story Estimates

| Story ID | Title | D1 | D2 | D3 | D4 | D5 | D6 | Raw | Adj | AI Estimated SP | Rationale |
|----------|-------|----|----|----|----|----|----|-----|-----|-----------------|-----------|
| BK-XXX-FE-01 | ... | 0 | 0 | 1 | 1 | 0 | 0 | 2 | - | 2 | [1-sentence justification] |

### Epic Total: X points (Y stories)

### Decomposition Flags
- [Story ID]: Scored 13+. Recommended split: [strategy]
```

## Constraints

- Never estimate in hours or days - points only
- Never assign 0 points - minimum is 1
- Stub epics or stories without acceptance criteria cannot be estimated; flag as "insufficient detail"
- If an epic has open questions that materially affect scope, note this as a risk modifier in D6 but still provide a best-current estimate
- Re-estimate when open questions resolve if the resolution changes scope

## Additional Reference

For deeper detail on scoring rationale and worked examples, see [reference.md](reference.md).
