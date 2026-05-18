---
applyTo: "**"
---

# Domain Tech Design Generator

Generates a Technical Design Document for a target domain by reading its Confluence backlog page as the authoritative source of features, epics, and stories, then synthesizing workshop/ODR discussions, knowledge base context, and the existing AWS-native architecture into a tech design that enables delivery.

## When to Use

- User provides a Confluence domain page URL (e.g., `https://<JIRA_INSTANCE>/wiki/spaces/<CONFLUENCE_SPACE>/pages/{id}/{Domain}+DomainID+{N}`)
- User asks to "generate a tech design" or "create a TDD" for a domain
- User wants architecture deliverables for a domain backlog

## Prerequisites

- Atlassian MCP server authenticated (call `getAccessibleAtlassianResources` to get cloud ID)
- Cloud ID: `b2337559-d66e-4f18-9f0f-be409d56ac32` (snsc-team)
- Confluence space ID: `5931012` (<CONFLUENCE_SPACE>)
- AWS CLI access for KB queries (`required_permissions: ["all"]`)

## Domain Hierarchy

The canonical delivery model follows this hierarchy:

| Level | Description | Example |
|---|---|---|
| **Domain** | Highest-level assemblage of features | Escrow, Bankruptcy, Foreclosure |
| **Feature** | Application feature within the domain | ESC-001 Create Escrow Record |
| **Epic** | Jira-level assemblage of related stories | ESC-001-01 Escrow Account Record Creation |
| **Story** | Independently prioritized dev-ready unit | Create escrow record for existing loan |

## Workflow

### Phase 1: Extract Domain Backlog from Confluence

1. **Parse the Confluence URL** - extract `pageId` from the URL path
2. **Fetch the domain page** via Atlassian MCP:
   ```
   getConfluencePage(cloudId, pageId, contentFormat="markdown")
   ```
3. **Fetch child feature pages**:
   ```
   getConfluencePageDescendants(cloudId, pageId, depth=2)
   ```
4. **Fetch each feature page** to get full PRD content:
   ```
   getConfluencePage(cloudId, childPageId, contentFormat="markdown")
   ```
5. **Extract the domain model**: domain name, domain prefix, feature list with IDs, epics per feature, cross-domain links

### Phase 2: Gather Workshop and ODR Context

Search three sources for domain-relevant technical context:

**A. workshops.json** - scan `docs/xd-playground/workshops/prototype/src/data/workshops.json`:
- Match workshops by `domain` field matching the target domain name
- Match discussions by `keyTopics[]`, `systemsMentioned[].context`, and `relatedDomains[]`
- Extract `sourcePath`, `summaryFile`, `implicationsFile` for each matched discussion
- Pay special attention to discussions with `sessionType` of `Technical Deep Dive` or `Technical`

**B. Discussion summaries** - scan `docs/discussions/{Domain}/`:
- Read all files in `odr/**/Summary/*.md` for the domain
- Read corresponding `Implications and Changes/*.md` files
- Also scan `docs/discussions/Workshop/**/Summary/*{Domain}*` for cross-workshop mentions
- Prioritize tech sessions (filenames containing `Tech` or `Technical`)

**C. Cross-domain discussions** - for each `relatedDomain` in workshops.json or the Confluence cross-domain links table:
- Scan those domains' discussions for mentions of the target domain
- Capture integration requirements and cross-cutting concerns

### Phase 3: Query Knowledge Base for Gaps

For every open question, ambiguous requirement, or missing technical context, query the KB before flagging for human review.

```bash
aws bedrock-agent-runtime retrieve \
  --knowledge-base-id JOVETQBNBE \
  --retrieval-query text="[contextual query about the gap]" \
  --retrieval-configuration 'vectorSearchConfiguration={numberOfResults=5}' \
  --query 'retrievalResults[].content.text' \
  --output text
```

Use `required_permissions: ["all"]` for network access.

Evaluate relevance per the KB enrichment protocol: discard noise, cite sources inline, log all queries in the KB Enrichment Log section of the TDD.

### Phase 4: Gather Architecture Context

Read existing architecture artifacts that apply to the target domain:

1. **Architecture doc**: `docs/architecture/{Domain Name}.md` (if exists)
2. **Database design**: `docs/architecture/database/service-{domain}-table-design.md` (if exists)
3. **State machines**: `docs/architecture/state-machines/{domain}-state-machines.md` (if exists)
4. **Domain events**: `docs/architecture/Domain Events.md` - extract events for owning services
5. **Microservices**: `docs/architecture/microservices.md` - service definitions
6. **Core conventions**: `docs/architecture/conventions/event-driven-messaging/README.md` for messaging patterns

If an architecture doc does not exist for this domain, the TDD becomes the first architecture artifact. Use patterns from existing architecture docs (Bankruptcy Management, Foreclosure Management) as structural references.

### Phase 5: Generate the Technical Design Document

Create the TDD at `docs/domains/{domain-slug}/tech-design.md` using the template at [tdd-template.md](tdd-template.md).

The Confluence domain page and its child feature pages are the backlog - read them as input but do not replicate them locally. The TDD's Document Information table links back to the source Confluence page.

**Key generation rules:**

- Every mermaid diagram must compile. Use `graph TB`, `sequenceDiagram`, or `stateDiagram-v2` syntax.
- Map each feature to owning services based on architecture docs and the feature's `OwningService` field from Confluence.
- Generate a C4 container diagram showing the domain's services, BFF layer, cross-cutting services, adapters, and external systems.
- Generate sequence diagrams for the top 3-5 critical workflows (features with `Priority: Critical`).
- Generate a domain event flow diagram showing published and consumed events.
- Use the DynamoDB single-table design conventions from `docs/architecture/database/README.md`.
- Use the event-driven messaging conventions from `docs/architecture/conventions/event-driven-messaging/README.md`.
- Source citations from workshop discussions use format: `(Source: {session name}, {date})`
- Mark genuinely unknown sections with `[TBD - requires {specific input}]`
- Do **not** include a dedicated Non-Functional Requirements section; platform SLOs and ops targets belong outside domain TDDs (see template blockquote after Security and RBAC).

### Phase 6: Register in workshops.json (if not present)

Check if the domain already exists in `docs/xd-playground/workshops/prototype/src/data/workshops.json`. If the domain has workshop entries, note them in the TDD. If not, flag for future registration when workshop content is created.

The TDD should reference workshop discussion IDs where they informed design decisions, creating a bidirectional link between the TDD and the workshop prototype.

### Phase 7: Confluence Sync (on approval)

After the TDD is reviewed and approved locally, push to Confluence. Users can also invoke the Cursor command **`/sync-domain-tdd-confluence`** (see `.cursor/commands/sync-domain-tdd-confluence.md`), which points here.

1. **Search for existing page**:
   ```
   searchConfluenceUsingCql(cloudId, cql="title = \"Tech Design: {Domain}\" AND space = <CONFLUENCE_SPACE>")
   ```
2. **Create or update**:
   - If not found: `createConfluencePage` with title `Tech Design: {Domain}`, parent = domain page ID, format = markdown
   - If found: `updateConfluencePage` with versionMessage describing the change

3. **Mermaid diagram links**: Confluence does not render Mermaid natively. For every section containing a Mermaid diagram, replace the diagram in the Confluence body with a link to the rendered version on GitHub. The link format is:
   ```
   [View rendered diagram on GitHub](https://github.com/<GITHUB_ORG>/intake/blob/main/docs/domains/{domain-slug}/tech-design.md#{anchor})
   ```
   Where `{anchor}` is the GitHub-generated heading anchor (lowercase, hyphens for spaces, special characters removed). For sections with multiple sub-diagrams (e.g., Service Flows with per-workflow sequence diagrams), link both the section and each sub-heading.

4. **Canonical version (required, match published Escrow pages)**:
   - **In the page header** (immediately after **Author**), include:
     ```
     **Canonical version**: [GitHub - tech-design.md](https://github.com/<GITHUB_ORG>/intake/blob/main/docs/domains/{domain-slug}/tech-design.md) (Mermaid diagrams render in GitHub)
     ```
   - **At the end of the page** (after Related Documents or final section), include:
     ```
     **Canonical version**: [GitHub - docs/domains/{domain-slug}/tech-design.md](https://github.com/<GITHUB_ORG>/intake/blob/main/docs/domains/{domain-slug}/tech-design.md). This Confluence page is a synchronized copy. All Mermaid diagrams render in the GitHub version.
     ```
   - Optionally include **`Confluence`**: link to this Tech Design page in <CONFLUENCE_SPACE> for bidirectional navigation (recommended in git `tech-design.md`).

Do NOT auto-push. The user must explicitly request Confluence sync after review.

## Output Structure

```
docs/domains/{domain-slug}/
└── tech-design.md      # Generated TDD (from tdd-template.md)
```

The Confluence domain page remains the authoritative backlog. The TDD links back to it in the Document Information table.

## Naming Conventions

| Item | Pattern | Example |
|---|---|---|
| Domain slug | lowercase, hyphenated | `escrow`, `bankruptcy-management` |
| Domain prefix | 2-4 uppercase letters from Confluence | `ESC`, `BK`, `FC` |
| TDD Confluence title | `Tech Design: {Domain Name}` | `Tech Design: Escrow` |

## Acronym Hover Registry

The TDD must define all domain-specific acronyms in a glossary table. These acronyms feed the workshop prototype's hover tooltip system. Format:

```markdown
## Glossary

| Acronym | Full Term | Context |
|---|---|---|
| TIE | Tax, Insurance, and Escrow | Monthly payment breakdown components |
| RESPA | Real Estate Settlement Procedures Act | Federal escrow regulation |
| FPI | Force-Placed Insurance | Insurance placed by servicer when borrower lapses |
```

When the domain is registered in workshops.json, these acronyms should be added to the prototype's acronym hover data.

## Validation Checklist

Before finalizing, verify:
- [ ] All Confluence features and epics are represented in the TDD
- [ ] Every mermaid diagram renders (no syntax errors)
- [ ] C4 container diagram covers all owning services from the backlog
- [ ] Domain events section lists published and consumed events with owning service
- [ ] Cross-domain dependencies match the Confluence cross-domain links table
- [ ] KB Enrichment Log section is present with all queries logged
- [ ] Workshop/ODR source citations are present for architecture decisions
- [ ] DynamoDB table design follows single-table conventions
- [ ] All acronyms are defined in the glossary
- [ ] Document Information table links back to the source Confluence domain page

## Additional Resources

- TDD template: [tdd-template.md](tdd-template.md)
- Sync protocol and workshops.json mapping: [reference.md](reference.md)
- Existing architecture docs: `docs/architecture/`
- KB enrichment protocol: `.cursor/rules/kb-enrichment.mdc`
- Epic template: `docs/templates/epic-template-v2.md`
- Event-driven messaging conventions: `docs/architecture/conventions/event-driven-messaging/README.md`
- DynamoDB conventions: `docs/architecture/database/README.md`
