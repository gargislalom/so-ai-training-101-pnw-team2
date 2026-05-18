---
applyTo: "**"
---

# IA Navigation Builder

Implements the Option D information architecture in the unified prototype shell, then runs an automated review-remediate loop to verify completeness against PRD requirements.

## Source of Truth

This skill uses the **PRD and Option D specification** as its design source - not Figma. The authoritative documents are:

| Document | What it provides | Path |
|---|---|---|
| **Prototype IA PRD** | Requirements, scope, feature prioritization | `requirements/features/prototype-information-architecture/PRD - Prototype Information Architecture.md` |
| **Option D Specification** | Tiered nav structure, domain list, persona mappings, nav behavior rules | `docs/xd-playground/information-architecture/option-d-hybrid-domain-dashboard.md` |
| **Loan Detail IA Review** | 9-tab structure, Event Log as header drawer | `docs/xd-playground/information-architecture/loan-detail-ia-review.md` |
| **Decision Records** | IA hierarchy before screen reconciliation, single unified CC, UX over dev best practices | `docs/discussions/Decisions/2026-04-01_Information-Architecture_*.md` |
| **Current Shell** | Existing implementation to modify | `docs/xd-playground/unified-shell/unified-shell.js` |

## Prerequisites

- PRD exists at the path above (read it fully before starting)
- Option D specification exists (read it fully - the tiered nav structure, domain list, and persona mapping are defined here)
- Unified shell is built and deployed (`docs/xd-playground/unified-shell/`)
- Existing domain prototypes are in place under `docs/xd-playground/`

## Workflow

### Phase 1: Gather Context

1. **Read the PRD** - `requirements/features/prototype-information-architecture/PRD - Prototype Information Architecture.md`
   - Extract all Section 4 requirements into a checklist
   - Note the 9-tab Loan Detail structure
   - Note the persona picker requirement and minimum personas
2. **Read Option D specification** - `docs/xd-playground/information-architecture/option-d-hybrid-domain-dashboard.md`
   - Extract the tiered nav structure (Pinned, Core, My Domains, Platform)
   - Extract the full domain list for My Domains
   - Extract persona-to-domain default mappings
   - Extract nav behavior rules (show more/less, pinning, Core always visible)
3. **Read current shell** - `docs/xd-playground/unified-shell/unified-shell.js`
   - Understand the current nav config arrays (`collectionsNav`, `servicingNav`, `sharedNav`)
   - Understand the context switcher mechanism (will be replaced)
   - Understand the `renderNav()`, `buildNavItem()`, and `loadContent()` functions
   - Catalog all existing `href` entries - these must be preserved in the new structure
4. **Read the shell HTML** - `docs/xd-playground/unified-shell/index.html`
   - Understand the sidebar DOM structure
   - Identify the context switcher buttons (will be replaced by persona picker)
   - Identify where the persona picker control should live (header area)
5. **Inventory existing domain prototypes** - glob `docs/xd-playground/*/prototype/*.html` and `docs/xd-playground/*/prototype-v2/*.html`
   - Build a mapping of domain → available pages
   - Identify domains with no existing prototype (these get placeholder dashboards)

### Phase 2: Build Navigation Config

Replace the current Option B nav arrays (`collectionsNav`, `servicingNav`, `sharedNav`) with an Option D tiered structure.

#### Navigation Data Model

```javascript
var navigationConfig = {
  core: [
    { label: 'Command Center', icon: 'space_dashboard', href: '<path>', breadcrumb: ['Core', 'Command Center'] },
    { label: 'Loans Dashboard', icon: 'assessment', href: '<path>', breadcrumb: ['Core', 'Loans Dashboard'] }
  ],
  domains: [
    {
      id: 'service-transfer',
      label: 'Service Transfer',
      icon: 'swap_horiz',
      href: '<dashboard path or null>',
      breadcrumb: ['My Domains', 'Service Transfer'],
      children: [ /* sub-pages if any */ ]
    },
    // ... one entry per domain from Option D
  ],
  platform: [
    { label: 'Investors', icon: 'currency_exchange', href: '<path>', breadcrumb: ['Platform', 'Investors'] },
    { label: 'Communications', icon: 'mail', href: '<path>', breadcrumb: ['Platform', 'Communications'] },
    { label: 'Compliance', icon: 'policy', breadcrumb: ['Platform', 'Compliance'] },
    { label: 'Administration', icon: 'admin_panel_settings', href: '<path>', breadcrumb: ['Platform', 'Administration'] },
    { label: 'Resources', icon: 'menu_book', breadcrumb: ['Platform', 'Resources'] }
  ]
};
```

#### Domain List (from Option D)

The My Domains section must include these domains, in this order:

1. Service Transfer
2. Escrow
3. Tax
4. Insurance
5. Cashiering
6. Collateral / Title / Lien
7. Loss Mitigation
8. Foreclosure
9. Bankruptcy
10. REO

#### Href Preservation

Every existing `href` from the current `collectionsNav`, `servicingNav`, and `sharedNav` must map to the correct location in the new structure. Build a mapping table:

| Current Location | Current href | New Location |
|---|---|---|
| Collections > Command Center | `/Collections/prototype/command-center.html` | Core > Command Center (or domain dashboard) |
| Collections > Delinquency Queues > Dashboard | `/Collections/prototype/dashboard.html` | Removed from nav (CC content decision deferred) |
| Foreclosure > Command Center | `/Foreclosure/prototype/command-center.html` | My Domains > Foreclosure (dashboard) |
| ... | ... | ... |

For domain-specific Command Center pages, the page still exists but is no longer a separate nav entry. The unified CC in Core replaces all domain CCs in the navigation. Individual domain CC pages can serve as domain dashboard content.

### Phase 3: Build Persona Config

```javascript
var personaConfig = {
  'foreclosure-specialist': {
    label: 'Foreclosure Specialist',
    defaultDomains: ['loss-mitigation', 'foreclosure', 'bankruptcy'],
    pinnedItems: ['foreclosure']
  },
  'asset-manager': {
    label: 'Asset Manager',
    defaultDomains: ['loss-mitigation', 'foreclosure', 'bankruptcy', 'reo', 'cashiering', 'collateral-title-lien'],
    pinnedItems: []
  },
  'escrow-specialist': {
    label: 'Escrow Specialist',
    defaultDomains: ['escrow', 'tax', 'insurance'],
    pinnedItems: ['escrow']
  },
  'cashier': {
    label: 'Cashier',
    defaultDomains: ['cashiering'],
    pinnedItems: ['cashiering']
  },
  'supervisor': {
    label: 'Supervisor',
    defaultDomains: null  // null = show all domains, no collapse
  }
};
```

Cross-reference persona defaults with the Option D specification. The spec provides example mappings; confirm the full set against the PRD's minimum persona list (Foreclosure Specialist, Asset Manager, Escrow Specialist, Cashier, Supervisor).

### Phase 4: Update Shell Rendering

Modify `unified-shell.js` to replace the current rendering logic:

1. **Remove** the context switcher (`setupContextSwitcher`, `.ctx-btn` handling, `#navCollections`/`#navServicing` toggling)
2. **Replace** `renderNav()` with a tiered renderer that builds four sections:

```
renderTieredNav(activePersonaId):
  1. Render PINNED section (from persona's pinnedItems, referencing domain entries)
  2. Render CORE section (always: Command Center + Loans Dashboard)
  3. Render MY DOMAINS section:
     a. If persona.defaultDomains is null → render all domains, no collapse
     b. Else → render defaultDomains at full weight, then a "Show more" toggle,
        then remaining domains (hidden by default, shown on toggle)
     c. "Show more" / "Show less" toggle controls visibility of out-of-role domains
  4. Render PLATFORM section (always: Investors, Communications, Compliance, Administration, Resources)
```

3. **Add visual section separators** - each tier gets a label (`★ PINNED`, `CORE`, `MY DOMAINS`, `PLATFORM`) and a horizontal rule between sections
4. **Add persona picker** - a `<select>` or custom dropdown in the header area (not the sidebar). On change, call `renderTieredNav(selectedPersonaId)` to re-render the sidebar with new role filtering.

#### CSS Updates

Add styles to `unified-shell.css` for:
- `.nav-tier-label` - section headers (PINNED, CORE, MY DOMAINS, PLATFORM)
- `.nav-tier-divider` - horizontal separator between tiers
- `.show-more-toggle` - the expand/collapse control for out-of-role domains
- `.persona-picker` - the header dropdown for switching personas
- `.pinned-indicator` - visual marker for pinned items (star icon)

### Phase 5: Wire Domain Dashboard Pages

Julie's Option D prototype includes dashboard pages for all 10 domains, both Core pages, and all Platform pages at `docs/xd-playground/information-architecture/prototypes/option-d/`. These also include `option-d.css` and `interactions.js` with persona switching and show more/less logic already built.

For each domain in the My Domains list:

1. **Option D page exists** (all domains) → use the Option D dashboard page as the nav entry point. See the domain mapping table in the Reference section.
2. **Siloed prototype also exists** (Escrow, Cashiering, Loss Mit, FC, BK, REO) → the Option D page is the dashboard entry point. Siloed prototype pages are still accessible for deeper drill-down content (command centers, loan detail variants, scenarios) and can be linked from domain dashboard pages or wired as child nav items.

Before building, **read the existing Option D prototype pages** to understand what Julie already built:
- Read `interactions.js` to understand persona switching and nav behavior logic already implemented
- Read `option-d.css` for existing tiered nav styles
- Read `command-center.html` to understand the unified CC structure
- Read `loan-detail.html` to verify 9-tab structure

Determine how much of the Option D prototype's interaction logic can be reused or adapted into the unified shell rather than reimplementing from scratch. The Option D prototype is a standalone IA demo; the unified shell must integrate the same patterns while loading existing domain prototype content via iframe.

### Phase 6: Update Shell HTML

Modify `docs/xd-playground/unified-shell/index.html`:

1. **Remove** context switcher buttons (`.ctx-btn` elements)
2. **Add** persona picker in the header:
   ```html
   <div class="persona-picker">
     <label for="personaSelect">Persona:</label>
     <select id="personaSelect">
       <option value="foreclosure-specialist">Foreclosure Specialist</option>
       <option value="asset-manager">Asset Manager</option>
       <option value="escrow-specialist">Escrow Specialist</option>
       <option value="cashier">Cashier</option>
       <option value="supervisor">Supervisor</option>
     </select>
   </div>
   ```
3. **Verify** sidebar container still has `id="sidebarNav"` for the renderer to target
4. **Add** Event Log icon in the header (if not already present):
   ```html
   <button class="header-icon-btn" id="eventLogToggle" title="Event Log">
     <span class="material-icons">history</span>
   </button>
   ```

### Phase 7: Validate

1. Serve locally: `cd docs/xd-playground && python3 -m http.server 8765`
2. Open `http://localhost:8765/unified-shell/index.html`
3. Verify all four nav tiers render with correct labels and separators
4. Switch personas via the picker - verify My Domains updates correctly
5. Click "Show more" / "Show less" - verify domain visibility toggles
6. Click each domain - verify it loads existing content or placeholder
7. Navigate to Loan Detail from a domain - verify 9 tabs render
8. Verify breadcrumbs update to reflect Option D hierarchy
9. Verify the context switcher is gone
10. Verify all previously-accessible pages are still reachable through the new nav

### Phase 8: Review-Remediate Loop (Automated)

After the implementation is validated, run an automated review-remediate loop that converges toward PRD compliance and self-terminates.

#### Convergence Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `maxCycles` | 5 | Hard ceiling on review-remediate iterations |
| `coverageThreshold` | 95 | Loop stops if overall requirement coverage reaches this percentage |
| `deltaThreshold` | 2 | Loop stops if coverage improved less than this percentage since the prior cycle |

#### Loop Execution

Initialize loop state before the first cycle:

- `cycle = 0`
- `priorCoverage = 0`
- `exclusionList = []` (accumulated "by design" IDs)
- `resolvedFindings = []` (finding IDs resolved in prior cycles)

**For each cycle** (while `cycle < maxCycles`):

1. **Increment** `cycle`

2. **Launch review subagent** using the Task tool:
   - Read and follow `.cursor/skills/ia-navigation-review/SKILL.md`
   - Pass: PRD path, Option D spec path, shell JS path, shell HTML path, `cycle` number
   - Pass: `exclusionList` (by-design items to skip)
   - Pass: `resolvedFindings` (for regression detection)
   - If this is the final cycle (`cycle == maxCycles`), indicate termination reason `max_cycles_reached`

3. **Parse structured output** from the review document's YAML frontmatter:
   - Extract `coverageOverall`, `findings.critical`, `findings.high`, `findings.medium`, `findings.byDesign`
   - Extract individual finding IDs and severities

4. **Accumulate exclusions**: add any new `BD-NNN` items from this cycle to `exclusionList`

5. **Compute delta**: `delta = coverageOverall - priorCoverage`

6. **Evaluate termination conditions** (stop if ANY is true):
   - `coverageOverall >= coverageThreshold` → reason: `coverage_met`
   - `delta < deltaThreshold` (and `cycle > 1`) → reason: `plateau`
   - `cycle >= maxCycles` → reason: `max_cycles_reached`
   - `findings.critical == 0 AND findings.high == 0` → reason: `no_critical_findings`

7. **If NOT terminating**: execute remediation on remaining findings (Critical first, then High, then Medium). Track which finding IDs are resolved this cycle and add them to `resolvedFindings`. Update `priorCoverage = coverageOverall`. Continue to next cycle.

8. **If terminating**: proceed to generate the convergence summary.

#### Graceful Parsing Fallback

If the review document lacks YAML frontmatter, fall back to:
- Search for "Overall Coverage: X%" in the document text
- Count lines starting with `### F-` to estimate total findings
- Count lines containing "Critical" / "High" / "Medium" for severity breakdown
- Log a warning that structured parsing failed and proceed with best-effort values

#### Convergence Summary

After the loop terminates, write a convergence summary to `docs/xd-playground/prototype-reviews/convergence-ia-navigation-<date>.md`:

```markdown
# Convergence Summary: IA Navigation

**Date**: <YYYY-MM-DD>
**PRD Source**: requirements/features/prototype-information-architecture/PRD - Prototype Information Architecture.md
**Termination Reason**: <coverage_met | plateau | max_cycles_reached | no_critical_findings>

## Metrics

| Metric | Value |
|--------|-------|
| Total Cycles | <N> |
| Starting Coverage | <cycle 1 coverage>% |
| Ending Coverage | <final coverage>% |
| Total Findings Identified | <count> |
| Findings Resolved | <count> |
| Findings Deferred (by design) | <count> |
| Findings Remaining | <count> |
| Regressions Detected | <count> |

## Per-Cycle Progression

| Cycle | Coverage | Delta | Critical | High | Medium | By Design | Resolved |
|-------|----------|-------|----------|------|--------|-----------|----------|
| 1 | X% | — | N | N | N | N | — |
| 2 | X% | +N% | N | N | N | N | N |

## Remaining Items

- F-NNN: [description] (severity)
- ...
```

Surface this summary to the user along with the final review document.

## Reference: Option D Domain Mapping

Julie's Option D prototype pages exist at `docs/xd-playground/information-architecture/prototypes/option-d/`. These are purpose-built for the Option D IA and should be used as the **primary** domain dashboard pages in the unified shell. The siloed domain prototypes are secondary sources for deeper content (command centers, loan detail variants, scenarios).

| Domain | Expected Icon | Option D Dashboard Page | Siloed Prototype (secondary) |
|---|---|---|---|
| Service Transfer | `swap_horiz` | `/information-architecture/prototypes/option-d/service-transfer.html` | None |
| Escrow | `savings` | `/information-architecture/prototypes/option-d/escrow.html` | `/Escrow/prototype/escrow-dashboard.html` |
| Tax | `receipt` | `/information-architecture/prototypes/option-d/tax.html` | None |
| Insurance | `shield` | `/information-architecture/prototypes/option-d/insurance.html` | None |
| Cashiering | `point_of_sale` | `/information-architecture/prototypes/option-d/cashiering.html` | `/Payment-Posting/prototype/dashboard.html` |
| Collateral / Title / Lien | `key` | `/information-architecture/prototypes/option-d/collateral.html` | None |
| Loss Mitigation | `handshake` | `/information-architecture/prototypes/option-d/loss-mitigation.html` | `/Loss-Mitigation/prototype-v2/index.html` |
| Foreclosure | `gavel` | `/information-architecture/prototypes/option-d/foreclosure.html` | `/Foreclosure/prototype/command-center.html` |
| Bankruptcy | `account_balance` | `/information-architecture/prototypes/option-d/bankruptcy.html` | `/bankruptcy/prototype/command-center.html` |
| REO | `real_estate_agent` | `/information-architecture/prototypes/option-d/reo.html` | `/REO/Master%20Prototype/Prototype-v2/index.html` |

### Core and Platform Pages (Option D)

| Page | Option D Path |
|---|---|
| Command Center | `/information-architecture/prototypes/option-d/command-center.html` |
| Loans Dashboard | `/information-architecture/prototypes/option-d/loans-dashboard.html` |
| Loan Detail (9 tabs) | `/information-architecture/prototypes/option-d/loan-detail.html` |
| Loan Detail + Queue Panel | `/information-architecture/prototypes/option-d/loan-detail-with-queue.html` |
| Investors | `/information-architecture/prototypes/option-d/investors.html` |
| Communications | `/information-architecture/prototypes/option-d/communications.html` |
| Compliance | `/information-architecture/prototypes/option-d/compliance.html` |
| Administration | `/information-architecture/prototypes/option-d/administration.html` |
| Resources | `/information-architecture/prototypes/option-d/resources.html` |

### Supporting Assets

| File | Purpose |
|---|---|
| `option-d.css` | Option D-specific styles (tiered nav, persona picker, domain dashboards) |
| `interactions.js` | Persona switching, show more/less, and navigation interaction logic |

## Reference: Loan Detail 9-Tab Structure

```
Loan Detail
├── Overview
├── Balances & Payments (sub-tabs: Overview, Payment Arrangements, Projected, History)
├── Escrow/Tax/Insurance (sub-tabs: Overview, Tax, Insurance, History)
├── Collateral
├── Contacts
├── Documents
├── Tasks
├── Interactions
├── Default (conditional, sub-tabs: Overview, Collections, Loss Mit, Foreclosure, Bankruptcy, REO)
└── Event Log → persistent header drawer (NOT a tab)
```
