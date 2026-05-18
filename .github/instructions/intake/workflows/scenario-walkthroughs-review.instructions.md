---
applyTo: "**"
---

# Prototype Demo Refactor Review

Compares the unified prototype demo implementation against the refactored proposal requirements. Produces actionable remediation items.

## Source of Truth

Compare implementation against the **refactor-prototype-demo-content** OpenSpec proposal - not the older `build-unified-prototype-scenarios` proposal.

| Document | What to check against | Path |
|---|---|---|
| **Proposal** | Scope of changes, impact areas | `openspec/changes/refactor-prototype-demo-content/proposal.md` |
| **Design** | Decisions, nav reference map, asset bar structure, chip spec | `openspec/changes/refactor-prototype-demo-content/design.md` |
| **Tasks** | Implementation checklist (8 task groups) | `openspec/changes/refactor-prototype-demo-content/tasks.md` |
| **Spec: Scenario Demo** | Simplified picker, decoupled persona, data preservation | `openspec/changes/refactor-prototype-demo-content/specs/prototype-scenario-demo/spec.md` |
| **Spec: Content** | Asset bar, chips, table columns, nav refs, grayscale, event log | `openspec/changes/refactor-prototype-demo-content/specs/unified-prototype-content/spec.md` |
| **Scenario Overview** | Reference loan field values for data verification | `docs/strategy-exploration/prototypes/shared-features-sessions/SCENARIO-OVERVIEW.md` |
| **Asset Bar Variant D** | Reference HTML/CSS for asset bar comparison | `docs/strategy-exploration/asset-bar/prototype/index.html` |

## Prerequisites

- OpenSpec proposal documents exist at the paths above
- Implementation has been completed (at least partially) by the builder skill or manual work
- Unified shell is running (`docs/xd-playground/unified-shell/`)

## Workflow

### Phase 1: Extract Requirements Checklist

Read both spec files and extract every testable requirement.

| ID | Requirement | Source Spec | Check Type |
|---|---|---|---|
| R-01 | Scenario picker shows exactly 2 entries (Loan A, Loan B) | scenario-demo | Config |
| R-02 | Selecting a loan loads correct scenario data JSON | scenario-demo | Behavior |
| R-03 | Scenario activation does NOT auto-select persona | scenario-demo | Behavior |
| R-04 | Persona picker works independently of scenario selection | scenario-demo | Behavior |
| R-05 | Clearing scenario reverts pages to static content | scenario-demo | Behavior |
| R-06 | Scenario data JSON files are unchanged (loan-a-reyes, loan-b-williams) | scenario-demo | Data |
| R-07 | All data-scenario-* injection continues functioning | scenario-demo | Behavior |
| R-08 | Asset bar Variant D on all loan detail pages (gray + collapsible white) | content | Layout |
| R-09 | Four standardized chips on all loan detail pages (type, legal, DPD, warnings) | content | Layout |
| R-10 | Warning count chip expands to show individual warnings | content | Behavior |
| R-11 | Loans dashboard tables use 10-column format | content | Layout |
| R-12 | Navigation items resolve to correct prototype pages per spreadsheet | content | Config |
| R-13 | Placeholder pages for items without prototypes | content | Config |
| R-14 | All prototypes use grayscale (except semantic alert colors) | content | Visual |
| R-15 | "Loan History" renamed to "Event Log" | content | Content |
| R-16 | No duplicate breadcrumbs on communications hub | content | Content |

If the specs have been updated since this skill was written, re-extract from the current documents.

### Phase 2: Inventory the Implementation

Read the implementation files and catalog what exists:

#### 2a: Shell and scenario registry

1. **Read `unified-shell.js`** - catalog:
   - `activateScenario()` function: does it still read `persona` field? (should NOT)
   - Does it still show scenario badge with loan name?
   - Does it pass `scenarioFile` to iframe URLs?
   - Scenario picker UI: how many entries render? Cards or list?

2. **Read `scenarios/index.json`** - catalog:
   - Total entry count (should be exactly 2)
   - Verify entries are `loan-a` and `loan-b`
   - Verify no `persona` field on entries
   - Verify `scenarioFile` references correct JSON filenames
   - Verify no leftover persona-specific entries (loan-a-escrow, loan-b-fc-specialist, etc.)

3. **Verify scenario data files are unchanged**:
   - `scenarios/loan-a-reyes.json` exists and is valid JSON
   - `scenarios/loan-b-williams.json` exists and is valid JSON
   - Compare file checksums or modification dates against known baseline if available

#### 2b: Navigation references

For each navigation item in the design.md nav reference map, verify the shell config points to the correct URL:

| L1 | Expected Reference | Actual Reference | Match? |
|---|---|---|---|
| Command Center | `Foreclosure/foreclosure-dashboard-queue-based/fc-command-center.html` | ... | ✓/✗ |
| Foreclosure | `Foreclosure/foreclosure-dashboard-queue-based/case-pipeline.html` | ... | ✓/✗ |
| Communications | `Foreclosure/foreclosure-dashboard-queue-based/communications.html` | ... | ✓/✗ |
| Investors | Investor list page | ... | ✓/✗ |
| Service Transfer | Offboarding only (no payoff sub-nav) | ... | ✓/✗ |
| Escrow | 2 sub-items: Analysis + Disbursement | ... | ✓/✗ |
| Cashiering | Placeholder | ... | ✓/✗ |
| Bankruptcy | Placeholder (in progress) | ... | ✓/✗ |
| Loss Mitigation | Placeholder (in progress) | ... | ✓/✗ |
| Tax, Insurance, Collateral/Title/Lien | Placeholder (no prototype) | ... | ✓/✗ |

Also verify Command Center page title is "Command Center" (not "Command Center - Foreclosure").

#### 2c: Asset bar and chips

For each loan detail page, check:
- Does it have the Variant D two-section asset bar (gray + white)?
- Is the financial summary bar collapsible?
- Does it have the four-chip strip (loan type, legal status, DPD, warning count)?
- Are chips wired with `data-scenario-field` attributes?
- Does the warning count chip have an expandable dropdown?
- Is the dropdown wired with `data-scenario-list` for individual warnings?

#### 2d: Loans dashboard tables

For each domain dashboard with a loans table, check the column order:
1. Actions (button) 2. SN Loan Number (last-worked subtext) 3. Loan Type (chip)
4. Warnings 5. Legal Status 6. Recovery Strategy
7. Borrower Name 8. Property State 9. Pool Group Number 10. Investor Name

Flag any non-standard columns or missing columns.

#### 2e: Grayscale

Scan prototype pages for colored fills and backgrounds. Flag any non-grayscale colors that are NOT semantic alert/warning colors (red, amber, blue for severity indicators).

#### 2f: Content fixes

- Search for "Loan History" or "History" tab labels - should all be "Event Log"
- Check communications hub page for duplicate breadcrumbs

### Phase 3: Requirement-by-Requirement Comparison

For each requirement from Phase 1, evaluate:

#### Scenario Framework (R-01 through R-07)

- **R-01**: Parse `index.json` - exactly 2 entries with IDs `loan-a` and `loan-b`
- **R-02**: Verify `activateScenario()` loads correct `scenarioFile` and navigates to `entryUrl`
- **R-03**: Verify `activateScenario()` does NOT contain persona auto-selection logic
- **R-04**: Verify persona picker still functions (renders, changes nav filtering)
- **R-05**: Verify scenario clearing restores static content
- **R-06**: Verify loan JSON files exist and are unchanged
- **R-07**: Verify `data-scenario-*` attributes still inject data on prototype pages

#### Content Alignment (R-08 through R-16)

- **R-08**: Check each loan detail page for Variant D asset bar
- **R-09**: Check each loan detail page for four-chip strip
- **R-10**: Verify warning chip dropdown expands with individual warnings
- **R-11**: Check each domain dashboard table for 10-column format
- **R-12**: Cross-reference nav config against design.md nav reference map
- **R-13**: Verify placeholder pages render for items without prototypes
- **R-14**: Scan for non-grayscale colors
- **R-15**: Search for "Loan History" / "History" labels
- **R-16**: Check communications hub for duplicate breadcrumbs

### Phase 4: Generate Review Document

Produce a markdown document at `docs/xd-playground/prototype-reviews/demo-refactor-review-<date>.md`.

#### Severity Classification

| Severity | Criteria | Examples |
|----------|----------|----------|
| **Critical** | Core requirement violation | Scenario picker still shows 15 entries, persona auto-selects on scenario activation, asset bar missing entirely |
| **High** | Functional gap affecting demo flow | Nav item points to wrong prototype, chips missing on a key loan detail page, table has wrong columns |
| **Medium** | Completeness or polish gap | Minor color remaining, one page missing grayscale, breadcrumb not fixed |

#### Structured Output Format

```markdown
---
target: "prototype-demo-refactor"
proposalSource: "openspec/changes/refactor-prototype-demo-content/"
implementationFiles:
  - "docs/xd-playground/unified-shell/unified-shell.js"
  - "docs/xd-playground/unified-shell/scenarios/index.json"
reviewDate: "<YYYY-MM-DD>"
cycle: <N>
coverageOverall: <percentage>
requirements:
  - id: "R-01"
    description: "Scenario picker shows 2 entries"
    status: "pass | fail | partial"
  - id: "R-02"
    description: "Selecting loan loads correct data"
    status: "pass | fail | partial"
  # ... one per requirement
findings:
  critical: <count>
  high: <count>
  medium: <count>
  byDesign: <count>
  total: <count>
---

# Prototype Demo Refactor Review

**Reviewed**: <date>
**Proposal Source**: `openspec/changes/refactor-prototype-demo-content/`
**Cycle**: <N>
**Overall Coverage**: <percentage>%

## Requirements Status

| ID | Requirement | Status | Notes |
|---|---|---|---|
| R-01 | Scenario picker shows 2 entries | ✅ Pass / ❌ Fail / ⚠️ Partial | ... |
| ... | ... | ... | ... |

## Navigation Reference Audit

| Nav Item | Expected | Actual | Status |
|---|---|---|---|
| Command Center | fc-command-center.html | ... | ✅/❌ |
| ... | ... | ... | ... |

## Asset Bar and Chip Status

| Page | Asset Bar Variant D | Collapsible | Four Chips | Warnings Dropdown | Status |
|---|---|---|---|---|---|
| [page name] | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ | ✅/❌ |

## Dashboard Table Status

| Dashboard | 10 Columns | Extra Columns | Missing Columns | Status |
|---|---|---|---|---|
| [dashboard name] | ✓/✗ | [list] | [list] | ✅/❌ |

## Grayscale Status

| Page | Non-grayscale Colors Found | Semantic (OK) | Non-semantic (Fix) | Status |
|---|---|---|---|---|
| [page name] | [colors] | [count] | [count] | ✅/❌ |

## Findings

### F-001: [Finding title]
- **Severity**: Critical | High | Medium
- **Requirement**: R-XX
- **File**: `<filepath>`
- **Description**: [What is missing or incorrect]
- **Expected**: [What the proposal requires]
- **Actual**: [What the implementation does]
- **Action**: [Specific remediation step]

## By Design (suppressed)

- **BD-001**: [Description] — Reason: [why this is acceptable]

## Priority Remediation Items

### Critical
- [ ] F-001: ...

### High
- [ ] F-003: ...

### Medium
- [ ] F-005: ...
```

#### Finding ID Convention

- `F-NNN` for actionable findings (sequential within a review)
- `BD-NNN` for "by design" items

#### "By Design" Classification

Classify as "by design" when:
- A domain prototype page doesn't exist yet (blocked on designer - bankruptcy, loss mitigation, loans dashboard)
- Escrow hub, tax hub, insurance hub are stretch goals per April 2 decisions
- Cashiering shows placeholder (explicit decision, not an oversight)
- Some dashboard summary metrics use approximate values (prototype fidelity)

When the invoking agent provides an **exclusion list**, skip those items entirely.

#### Coverage Calculation

```
coverageOverall = (requirements_passing / total_requirements) * 100
```

Where `total_requirements` = 16, `requirements_passing` = count with status "pass", "partial" counts as 0.5.

### Phase 5: Browser Verification with playwright-cli

Use `playwright-cli` (installed at `.claude/skills/playwright-cli`) for live browser verification of behavioral requirements (R-01 through R-05, R-07, R-10).

#### Prerequisites

- Local server running: `cd docs/xd-playground && python3 -m http.server 8765`
- Read `.claude/skills/playwright-cli/SKILL.md` for full command reference

#### Verification Sequence

```bash
playwright-cli open http://localhost:8765/unified-shell/index.html
playwright-cli snapshot

# R-01: Verify scenario picker shows exactly 2 loan cards
# Click "Scenarios" button, snapshot, count scenario-card elements
playwright-cli click <scenarios-btn-ref>
playwright-cli snapshot

# R-02: Activate Loan A, verify data loads
playwright-cli click <loan-a-card-ref>
playwright-cli snapshot
# Verify scenario badge text contains "LOAN A"

# R-03: Verify persona picker was NOT auto-changed
# Check persona display still shows previous/default persona
playwright-cli snapshot

# R-04: Change persona independently, verify nav updates
playwright-cli click <persona-picker-ref>
playwright-cli snapshot
playwright-cli click <different-persona-ref>
playwright-cli snapshot

# R-07: Navigate to a loan detail page, verify data injection
playwright-cli click <nav-item-ref>
playwright-cli snapshot
# Use run-code to check iframe content for scenario data
playwright-cli run-code "async page => {
  const frame = page.locator('iframe#content-frame').contentFrame();
  const chips = await frame.locator('.chip-strip .chip').count();
  return { chipCount: chips };
}"

# R-10: Verify warning chip dropdown expands
playwright-cli run-code "async page => {
  const frame = page.locator('iframe#content-frame').contentFrame();
  await frame.locator('.chip-warning').click();
  const dropdown = await frame.locator('.warnings-dropdown').isVisible();
  return { warningDropdownVisible: dropdown };
}"

# R-05: Clear scenario, verify revert
playwright-cli click <clear-scenario-ref>
playwright-cli snapshot

playwright-cli close
```

Adapt ref IDs from actual snapshots. Use `run-code` with `contentFrame()` for iframe-hosted prototype pages.

#### When to Use playwright-cli vs. Static Analysis

| Check Type | Method |
|---|---|
| Config (R-01, R-06, R-12, R-13) | Read files directly |
| Layout (R-08, R-09, R-11) | Read HTML + playwright-cli screenshot |
| Behavior (R-02, R-03, R-04, R-05, R-07, R-10) | playwright-cli |
| Visual (R-14) | playwright-cli screenshot + CSS analysis |
| Content (R-15, R-16) | Read files directly |

### Phase 6: Execute Remediations (if requested)

1. Work through items by priority (Critical → High → Medium)
2. Reference the specific proposal requirement and design decision
3. Make surgical edits to shell JS, registry JSON, or HTML pages
4. Re-verify each fix using playwright-cli for behavioral items

#### Regression Check

When executing remediations after cycle 1, compare findings against prior resolved items. Re-run the playwright-cli verification sequence after each fix. If a previously resolved finding reappears:
- Flag as `REGRESSION`
- Escalate severity one level (Medium → High, High → Critical)
- Prioritize above same-severity non-regression findings

## When Invoked as Reviewer Agent

When called from `scenario-walkthroughs-builder` after implementation:

1. Accept: proposal paths, shell JS path, registry path, cycle number, exclusion list, resolved-findings list
2. Run full review workflow (Phases 1-4)
3. Return the **complete review document** including YAML frontmatter for the parent agent to parse
4. Skip items in the exclusion list
5. Check for regressions against the resolved-findings list
