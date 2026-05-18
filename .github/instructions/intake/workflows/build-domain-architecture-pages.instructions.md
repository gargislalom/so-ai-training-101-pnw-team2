---
applyTo: "**"
---

Build C2 container architecture, domain events, and epic dependency tabs for a feature domain in the workshop prototype.

The user will provide or reference a feature under `requirements/features/`. If not specified, ask which feature to target.

---

## Prerequisites

Before running, confirm:
1. The feature has an `epics/` directory under `requirements/features/{feature-name}/`
2. At least one of these exists: `cross-epic-technical-flow*.md`, `gap-analysis*.md`, `story-point-estimation*.md`
3. The domain already exists in `c4-model.json` `containers.domains` (has a `domainId`)

If prerequisites are missing, stop and tell the user what's needed.

## Step 1: Gather Feature Data

Read these files from `requirements/features/{feature-name}/`:

| File pattern | Extract |
|---|---|
| `epics/*.md` (first 30 lines each) | Epic IDs, names, story counts, story points |
| `story-point-estimation*.md` | Aggregate totals (epics, stories, SP) |
| `cross-epic-technical-flow*.md` | Epic dependency chains, domain events, service ownership |
| `gap-analysis*.md` | Service boundaries, cross-cutting concerns |

Also check `docs/contracts/asyncapi/<PRODUCT_SLUG>-domain-events.yaml` for events in the `{domain}.*` namespace.

From the gathered data, derive:

- **Users**: role names who interact with this domain
- **Core services**: the primary domain service(s) and their responsibilities
- **Cross-cutting services**: service-tasks, service-comms, service-borrower-payments, etc.
- **Adapters**: adapter-{vendor} with integration method
- **External systems**: vendor systems with short descriptions
- **Published events**: events the domain service publishes, with coverage status
- **Consumed events**: cross-domain events consumed, with source service
- **Epic dependencies**: directed graph of epic-to-epic dependencies

## Step 2: Determine Naming Convention

Derive a short prefix from the domain name:

| Domain | Prefix | Service name |
|---|---|---|
| bankruptcy | Bk | service-bankruptcy |
| foreclosure | Fc | service-foreclosure |
| reo | Reo | service-reo |
| collections | Col | service-collections |
| insurance | Ins | service-insurance |

Use `{Prefix}` for file and function names. Use `{domainId}` for the registry key (matches `c4-model.json`).

## Step 3: Create Three Files

All files go under: `docs/xd-playground/workshops/prototype/src/components/architecture/domains/{domainId}/`

### File 1: `{Prefix}C2Diagram.ts`

Exports two functions:

```typescript
export function build{Name}C2Diagram(): string { ... }
export function get{Prefix}NodeRoutes(): Record<string, string> { ... }
```

Structure the Mermaid flowchart with these subgraphs in order:
1. **Users** - domain user roles (direction LR)
2. **BFF Layer** - bff-loan-servicing with domain-specific description
3. **Core Domain Services** - primary service(s) with key responsibilities
4. **Cross-Cutting Services** - shared services this domain uses (direction LR)
5. **Adapter Layer** - vendor adapters (direction LR)
6. **External Systems** - external vendor systems (direction LR)

Edges:
- Solid arrows for synchronous calls (Users -> BFF -> Core -> Cross-cutting/Adapters -> External)
- Dashed arrows with labels for key domain events between services
- `click` handlers on external systems and adapters for navigation

Node routes map Mermaid node IDs to `/systems/{system-id}` paths using IDs from `c4-model.json`.

Reference implementation: `docs/xd-playground/workshops/prototype/src/components/architecture/domains/reo/ReoC2Diagram.ts`

### File 2: `{Prefix}DomainEventsTab.tsx`

React component with two sections:

```tsx
import MermaidDiagram from '../../MermaidDiagram';
import CoverageLegend, { EVENT_MERMAID_CFG, EVENT_STYLE_DEFS } from '../../CoverageLegend';
```

**Published events diagram** (`graph LR`):
- Source node: the domain's primary service
- Event nodes using stadiums `(["event-name"])` with coverage class:
  - `:::covered` - dedicated story exists
  - `:::partial` - implicit in another story
  - `:::missing` - no implementing story
  - `:::undoc` - not in architecture doc / AsyncAPI
- Subscriber nodes: downstream services consuming each event

**Consumed events diagram** (`graph LR`):
- Source nodes: external services publishing events
- Event nodes with coverage classes
- Target node: the domain's primary service
- Use dashed lines (`-.->`) for missing/undocumented events

Always append `EVENT_STYLE_DEFS` at the end of each diagram string.

Reference implementation: `docs/xd-playground/workshops/prototype/src/components/architecture/domains/foreclosure/FcDomainEventsTab.tsx`

### File 3: `{Prefix}DependencyMapTab.tsx`

React component showing the epic dependency graph:

```tsx
import MermaidDiagram from '../../MermaidDiagram';
```

- Summary line with total epics, stories, SP, and notable constraints (co-delivery pairs, etc.)
- Mermaid `graph TD` with subgraphs grouping epics by tier (Foundation, Core, Downstream, etc.)
- Each epic node: `E{num}["{num}: {Name}<br/>{SP} SP, {stories} stories"]`
- Dependency edges between epics
- `style` directives: `fill:#d4edda` for entry points (green), `fill:#f8d7da` for terminal nodes (red)
- Do NOT include wave sequencing unless the feature has explicit wave assignments

Reference implementation: `docs/xd-playground/workshops/prototype/src/components/architecture/domains/foreclosure/FcDependencyMapTab.tsx`

## Step 4: Register in DOMAIN_FEATURES

Edit `docs/xd-playground/workshops/prototype/src/pages/ProgramArchitecturePage.tsx`:

1. Add three import lines following the existing pattern:

```typescript
import { build{Name}C2Diagram, get{Prefix}NodeRoutes } from '../components/architecture/domains/{domainId}/{Prefix}C2Diagram';
import {Prefix}DomainEventsTab from '../components/architecture/domains/{domainId}/{Prefix}DomainEventsTab';
import {Prefix}DependencyMapTab from '../components/architecture/domains/{domainId}/{Prefix}DependencyMapTab';
```

2. Add an entry to the `DOMAIN_FEATURES` object:

```typescript
{domainId}: {
  buildC2Diagram: build{Name}C2Diagram,
  getNodeRoutes: get{Prefix}NodeRoutes,
  tabs: [
    { label: 'Domain Events', param: 'events', Component: {Prefix}DomainEventsTab },
    { label: 'Epic Dependencies', param: 'dependencies', Component: {Prefix}DependencyMapTab },
  ],
},
```

## Step 5: Cross-Domain Event Reconciliation

After building the new domain's event diagrams, reconcile events across all registered domains.

### Why

Each domain's published/consumed diagrams are authored independently. When a new domain is added - or any domain's events are updated - subscriber/producer relationships across other domains may become stale. This step closes the loop.

### Procedure

1. **Build an event ledger** - Collect every event from all `{Prefix}DomainEventsTab.tsx` files:

| Source Service | Event | Subscriber(s) shown |
|---|---|---|
| service-bankruptcy | case-created | service-foreclosure, service-collections, service-escrow, investor-reporting |
| service-foreclosure | sale-completed | service-reo, investor-reporting |
| ... | ... | ... |

2. **Cross-reference published -> consumed** - For each domain's published events, check whether every listed subscriber has a matching entry in its own consumed diagram. Flag mismatches:
   - **Subscriber listed in publisher diagram but not in consumer's consumed diagram** - Add the event to the consumer's consumed diagram
   - **Consumer diagram references a producer event that doesn't appear in the producer's published diagram** - Add the event to the producer's published diagram (or flag as undocumented)

3. **Identify new cross-domain consumers** - For each newly created event, ask:
   - Does this event represent a lifecycle transition another domain reacts to? (e.g., `sale-completed` triggers REO property creation, `case-created` triggers FC auto-hold)
   - Does any existing domain's C2 diagram show a dependency on this service without a corresponding event subscription?
   - Are there cross-cutting services (tasks, comms, payments) that should also subscribe?

4. **Update affected diagrams** - Edit each out-of-date `{Prefix}DomainEventsTab.tsx` to add the missing published subscribers or consumed events. Use `:::partial` for newly identified cross-domain connections that lack a dedicated story.

5. **Document the reconciliation** - Add a comment block at the top of each modified file noting the reconciliation pass:

```typescript
// Cross-domain event reconciliation: {date}
// Added: {brief list of changes}
```

### Reconciliation Triggers

Run this step:
- When building architecture pages for a new domain (always)
- When adding events to an existing domain
- When epic analysis reveals new cross-domain flows
- Periodically as a hygiene pass across all domains

## Step 6: Verify

Run `npx tsc --noEmit` from `docs/xd-playground/workshops/prototype/` to confirm clean compilation.

## Coverage Classification Rules

| Status | Criteria | Mermaid class |
|---|---|---|
| Covered | A story explicitly owns publishing/consuming this event | `:::covered` |
| Partial | Event is published as a side-effect of another story, or consumer exists but no dedicated story | `:::partial` |
| Missing | Architecture doc defines the event but no story implements it | `:::missing` |
| Not in Arch Doc | Event appears in epics but is not in the architecture doc or AsyncAPI contract | `:::undoc` |

## Checklist

```
- [ ] Read feature epics and cross-epic flow
- [ ] Identify users, services, adapters, external systems
- [ ] Identify published and consumed domain events with coverage
- [ ] Map epic dependency graph
- [ ] Create {Prefix}C2Diagram.ts
- [ ] Create {Prefix}DomainEventsTab.tsx
- [ ] Create {Prefix}DependencyMapTab.tsx
- [ ] Register in DOMAIN_FEATURES
- [ ] Cross-domain event reconciliation (published <-> consumed across all domains)
- [ ] TypeScript compiles clean
```
