---
applyTo: "**"
---

# IA Navigation Review

Systematically compares the unified prototype shell's navigation implementation against PRD requirements and the Option D specification. Produces actionable remediation items.

## Source of Truth

This skill compares implementation against **PRD requirements and specification documents** - not Figma. The comparison targets are:

| Document | What to check against | Path |
|---|---|---|
| **Prototype IA PRD** | Section 4 UX requirements (the checklist) | `requirements/features/prototype-information-architecture/PRD - Prototype Information Architecture.md` |
| **Option D Specification** | Tiered nav structure, domain list, persona mappings, nav behavior rules | `docs/xd-playground/information-architecture/option-d-hybrid-domain-dashboard.md` |
| **Loan Detail IA Review** | 9-tab structure, Event Log as header drawer | `docs/xd-playground/information-architecture/loan-detail-ia-review.md` |
| **Decision Records** | Approved architectural decisions | `docs/discussions/Decisions/2026-04-01_Information-Architecture_*.md` |

## Prerequisites

- PRD and Option D specification exist at the paths above
- Unified shell implementation exists (`docs/xd-playground/unified-shell/`)
- Implementation has been completed (at least partially) by the ia-navigation-builder skill or manual work

## Workflow

### Phase 1: Extract Requirements Checklist

Read the PRD Section 4 (Product Requirements > User Experience Requirements) and extract every testable requirement into a checklist. Each requirement becomes a review item.

Expected requirements (from the current PRD):

| ID | Requirement | Check Type |
|---|---|---|
| R-01 | Four tiered nav sections: Pinned, Core, My Domains, Platform | Structure |
| R-02 | Core always displays Command Center and Loans Dashboard | Structure |
| R-03 | My Domains displays role-filtered domain dashboards | Behavior |
| R-04 | "Show more" / "Show less" toggle for out-of-role domains | Behavior |
| R-05 | Platform displays Investors, Communications, Compliance, Administration, Resources | Structure |
| R-06 | Pinned Items at top, preconfigured per persona | Structure |
| R-07 | Persona picker switches role context, updates My Domains | Behavior |
| R-08 | Minimum personas: FC Specialist, Asset Manager, Escrow Specialist, Cashier, Supervisor | Config |
| R-09 | Single unified Command Center in Core (no domain-specific CCs in nav) | Structure |
| R-10 | Each domain links to dashboard page (existing content or placeholder) | Navigation |
| R-11 | Loan Detail displays 9 tabs (Overview, B&P, ETI, Collateral, Contacts, Documents, Tasks, Interactions, Default) | Structure |
| R-12 | Event Log accessible via persistent header icon, not a tab | Structure |
| R-13 | Domain prototype native chrome hidden via CSS injection | Style |
| R-14 | Breadcrumbs reflect Option D hierarchy | Behavior |

If the PRD has been updated since this skill was written, re-extract requirements from the current document rather than relying on this list.

### Phase 2: Inventory the Implementation

Read the implementation files and catalog what exists:

1. **Read `unified-shell.js`** - catalog:
   - Navigation data structure (what arrays/objects define the nav)
   - Tier separation (are Pinned, Core, My Domains, Platform distinct sections?)
   - Rendering logic (does `renderNav` or equivalent build tiered sections?)
   - Persona/role configuration (what personas are defined, what domain mappings exist)
   - Show more/less toggle logic
   - Context switcher presence (should be removed)
   - All `href` entries and their breadcrumb paths

2. **Read `unified-shell/index.html`** - catalog:
   - Sidebar DOM structure (section containers, labels, dividers)
   - Persona picker presence and location (should be in header)
   - Context switcher presence (should be removed)
   - Event Log icon in header
   - Prototype banner

3. **Read `unified-shell.css`** - catalog:
   - Tier label styles (`.nav-tier-label` or equivalent)
   - Section divider styles
   - Show more/less toggle styles
   - Persona picker styles
   - Pinned item styles

4. **Glob domain dashboard pages** - for each domain in the Option D list, check:
   - Does a page exist at the expected path?
   - Is it using Julie's Option D prototype page (`information-architecture/prototypes/option-d/<domain>.html`) or a siloed prototype page?
   - Does the nav config reference it correctly?
   - Also check for Option D supporting assets: `option-d.css`, `interactions.js` (these contain persona switching and show more/less logic that may have been reused)

### Phase 3: Requirement-by-Requirement Comparison

For each requirement extracted in Phase 1, evaluate the implementation:

#### Structure Checks (R-01, R-02, R-05, R-06, R-09, R-11, R-12)

- Parse the JS navigation config and verify the data model has distinct tiers
- Count items in each tier against the specification
- Verify Command Center appears once in Core, not under any domain
- Verify no domain-specific CC entries exist in the nav hierarchy
- Check Loan Detail tab configuration for exactly 9 tabs
- Check for Event Log header icon (not a tab)

#### Behavior Checks (R-03, R-04, R-07, R-14)

- Verify persona config exists with domain mappings
- Verify the rendering logic filters domains based on active persona
- Verify "Show more" / "Show less" toggle exists and controls domain visibility
- Verify persona picker triggers re-render of the sidebar
- Verify breadcrumb paths use Option D hierarchy (e.g., "My Domains > Foreclosure" not "Collections > Foreclosure")

#### Navigation Checks (R-10)

- For each domain in the Option D list, verify a nav entry exists with a valid href
- Verify the href points to an existing HTML file
- Verify domains without prototypes have placeholder pages

#### Config Checks (R-08)

- Verify at least 5 personas are configured
- Verify each persona has a `defaultDomains` mapping
- Cross-reference persona domain defaults against the Option D specification

#### Style Checks (R-13)

- Verify CSS injection still hides domain page chrome (`.app-header`, `.app-sidebar`, etc.)
- Verify the injection CSS is still present in the shell JS

#### Domain Completeness Check

Cross-reference the implementation's domain list against the Option D specification:

| Domain (Option D) | Present in nav? | Has href? | Uses Option D page? | Page exists? | Breadcrumb correct? |
|---|---|---|---|---|---|
| Service Transfer | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |
| Escrow | ... | ... | ... | ... | ... |
| Tax | ... | ... | ... | ... | ... |
| Insurance | ... | ... | ... | ... | ... |
| Cashiering | ... | ... | ... | ... | ... |
| Collateral / Title / Lien | ... | ... | ... | ... | ... |
| Loss Mitigation | ... | ... | ... | ... | ... |
| Foreclosure | ... | ... | ... | ... | ... |
| Bankruptcy | ... | ... | ... | ... | ... |
| REO | ... | ... | ... | ... | ... |

Option D prototype pages are at `docs/xd-playground/information-architecture/prototypes/option-d/<domain>.html`. These are the preferred dashboard pages. Siloed domain prototypes (`docs/xd-playground/<Domain>/prototype/`) are secondary sources for deeper drill-down content.

#### Href Preservation Check

Verify every `href` from the prior nav configuration is still reachable through the new structure. Build a table:

| Prior href | Still in nav? | New location | Accessible? |
|---|---|---|---|
| `/Collections/prototype/command-center.html` | ✓/✗ | ... | ✓/✗ |
| ... | ... | ... | ... |

Pages that were domain-specific CCs and are now removed from nav should still be loadable if accessed directly (not broken), but need not be in the sidebar.

### Phase 4: Generate Review Document

Produce a markdown document at `docs/xd-playground/prototype-reviews/ia-navigation-review-<date>.md`.

The document MUST begin with a YAML frontmatter block containing machine-parseable metrics, followed by human-readable markdown analysis.

#### Severity Classification

| Severity | Criteria | Examples |
|----------|----------|----------|
| **Critical** | Structural requirement violation - missing tier, wrong tab count, CC not unified | Missing "My Domains" section, 10 tabs instead of 9, domain-specific CCs still in nav |
| **High** | Behavior requirement violation - persona filtering broken, show more/less missing, breadcrumbs wrong | Persona picker doesn't update domains, "Show more" absent, breadcrumb shows old hierarchy |
| **Medium** | Polish - missing placeholder page, icon mismatch, label wording, styling gap | Domain uses wrong icon, tier label missing, placeholder page not styled |

#### Structured Output Format

```markdown
---
target: "ia-navigation"
prdSource: "requirements/features/prototype-information-architecture/PRD - Prototype Information Architecture.md"
optionDSource: "docs/xd-playground/information-architecture/option-d-hybrid-domain-dashboard.md"
implementationFiles:
  - "docs/xd-playground/unified-shell/unified-shell.js"
  - "docs/xd-playground/unified-shell/index.html"
  - "docs/xd-playground/unified-shell/unified-shell.css"
reviewDate: "<YYYY-MM-DD>"
cycle: <N>
coverageOverall: <percentage>
requirements:
  - id: "R-01"
    description: "Four tiered nav sections"
    status: "pass | fail | partial"
  - id: "R-02"
    description: "Core always displays CC and Loans Dashboard"
    status: "pass | fail | partial"
  # ... one per requirement
findings:
  critical: <count>
  high: <count>
  medium: <count>
  byDesign: <count>
  total: <count>
---

# IA Navigation Review

**Reviewed**: <date>
**PRD Source**: `requirements/features/prototype-information-architecture/PRD - Prototype Information Architecture.md`
**Cycle**: <N>
**Overall Coverage**: <percentage>%

## Requirements Status

| ID | Requirement | Status | Notes |
|---|---|---|---|
| R-01 | Four tiered nav sections | ✅ Pass / ❌ Fail / ⚠️ Partial | ... |
| R-02 | Core always displays CC and Loans Dashboard | ... | ... |
| ... | ... | ... | ... |

## Domain Completeness

| Domain | In Nav | Has Href | Page Exists | Breadcrumb OK | Status |
|---|---|---|---|---|---|
| Service Transfer | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ | ✅/❌ |
| ... | ... | ... | ... | ... | ... |

## Href Preservation

| Prior href | Reachable | New Location |
|---|---|---|
| ... | ✓/✗ | ... |

## Findings

### F-001: [Finding title]
- **Severity**: Critical | High | Medium
- **Requirement**: R-XX
- **File**: `<filepath>` > `<function or CSS selector>`
- **Description**: [What is missing or incorrect]
- **Expected**: [What the PRD/spec requires]
- **Actual**: [What the implementation does]
- **Action**: [Specific remediation step]

### F-002: [Finding title]
...

## By Design (suppressed)

Items below are acceptable implementation limitations, not requirement violations:

- **BD-001**: [Description] — Reason: [why this is acceptable]

## Priority Remediation Items

### Critical (requirement violations)
- [ ] F-001: ...

### High (behavior gaps)
- [ ] F-003: ...

### Medium (polish)
- [ ] F-005: ...
```

#### Finding ID Convention

- `F-NNN` for actionable findings (sequential within a review)
- `BD-NNN` for "by design" items (acceptable prototype limitations)

Findings MUST be ordered by severity: Critical first, then High, then Medium.

#### "By Design" Classification

Classify a finding as "by design" (not a requirement violation) when:
- Interactive pinning is not implemented (PRD lists it as "Next" priority)
- Deep-linking from domain dashboard to loan detail with tab pre-selection is not implemented (PRD lists it as "Next")
- Quick Find (Ctrl+K) is not implemented (PRD lists it as "Later")
- Permission-based Platform item visibility is not implemented (PRD lists it as "Later")
- Domain dashboard content is placeholder (screen content reconciliation is out of scope per Decision IA-2026-04-01-001)
- Command Center page content is placeholder (CC content alignment deferred per Decision IA-2026-04-01-003)

When the invoking agent provides an **exclusion list**, skip those items entirely.

#### Coverage Calculation

```
coverageOverall = (requirements_passing / total_requirements) * 100
```

Where:
- `total_requirements` = count of requirements extracted in Phase 1
- `requirements_passing` = count of requirements with status "pass"
- "partial" counts as 0.5 toward passing

### Phase 5: Execute Remediations (if requested)

If the invoking agent or user requests fixes:

1. Work through remediation items by priority (Critical → High → Medium)
2. For each item, reference the specific PRD requirement and Option D spec section
3. Make surgical edits to shell JS/HTML/CSS files
4. Re-verify each fix against the requirement

#### Regression Check

When executing remediations in a cycle after cycle 1, compare the current findings against the prior cycle's resolved items. If a previously resolved finding reappears:

- Flag it as `REGRESSION` in the finding description
- Escalate its severity one level (Medium → High, High → Critical)
- Prioritize regressions above same-severity non-regression findings

## When Invoked as Reviewer Agent

When called from `ia-navigation-builder` after implementation:

1. Accept from the parent agent: PRD path, Option D spec path, shell JS path, shell HTML path, cycle number, and (optionally) an exclusion list and resolved-findings list
2. Run the full review workflow (Phases 1-4)
3. Return the **complete review document** including YAML frontmatter so the parent agent can parse `coverageOverall`, `findings` counts, and individual finding details
4. If an exclusion list was provided, do not re-report those items
5. If a resolved-findings list was provided, check for regressions (see Phase 5 Regression Check)
6. The parent agent uses the structured output to evaluate convergence and decide whether to continue

## Comparison Heuristics

### Navigation Structure Parsing

Parse `unified-shell.js` for the navigation data model. Look for:
- Object/array definitions containing `label`, `icon`, `href`, `breadcrumb` properties
- Tier-separation logic (distinct arrays or object keys for Pinned/Core/My Domains/Platform)
- The rendering function that builds sidebar DOM from the config

### Persona Config Parsing

Look for persona definitions containing:
- Persona ID / label mappings
- `defaultDomains` or equivalent role-to-domain mapping
- Pinned item configuration per persona

### DOM Structure Verification

Parse `index.html` for:
- Sidebar section containers with tier-specific IDs or classes
- Persona picker `<select>` or custom dropdown in the header
- Absence of context switcher buttons (`.ctx-btn`)
- Event Log icon button in the header

### Breadcrumb Verification

For each nav item with a `breadcrumb` array, verify:
- First element matches the tier name ("Core", "My Domains", "Platform")
- Subsequent elements match the domain/page hierarchy
- No legacy breadcrumb paths remain (e.g., "Collections > ..." or "Servicing > ...")
