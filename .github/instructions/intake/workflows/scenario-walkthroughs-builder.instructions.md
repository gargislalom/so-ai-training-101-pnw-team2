---
applyTo: "**"
---

# Prototype Demo Refactor Builder

Implements the refactored unified prototype demo, then runs an automated review-remediate loop to verify completeness.

## Source of Truth

| Document | What it provides | Path |
|---|---|---|
| **Proposal** | Scope, rationale, impact | `openspec/changes/refactor-prototype-demo-content/proposal.md` |
| **Design** | Decisions, nav reference map, asset bar structure, chip spec | `openspec/changes/refactor-prototype-demo-content/design.md` |
| **Tasks** | Implementation checklist (8 task groups) | `openspec/changes/refactor-prototype-demo-content/tasks.md` |
| **Spec: Scenario Demo** | Simplified picker, decoupled persona, data preservation | `openspec/changes/refactor-prototype-demo-content/specs/prototype-scenario-demo/spec.md` |
| **Spec: Content** | Asset bar, chips, table columns, nav refs, grayscale, event log | `openspec/changes/refactor-prototype-demo-content/specs/unified-prototype-content/spec.md` |
| **Daily Checkin #4** | Meeting decisions driving this refactor | `docs/discussions/XD-Prototyping/2026-04-02-Daily-Checkin/Summary/2026-04-02_XD-Prototyping_Summary.md` |
| **Scenario Overview** | Reference loan field values, chips, warnings, event logs | `docs/strategy-exploration/prototypes/shared-features-sessions/SCENARIO-OVERVIEW.md` |
| **Asset Bar Variant D** | Reference HTML/CSS for the standardized asset bar | `docs/strategy-exploration/asset-bar/prototype/index.html` |
| **Current Shell** | Existing implementation to modify | `docs/xd-playground/unified-shell/unified-shell.js` |
| **Scenario Loader** | Existing data injection logic (preserve as-is) | `docs/xd-playground/unified-shell/scenario-loader.js` |
| **Scenario Registry** | Existing index to simplify | `docs/xd-playground/unified-shell/scenarios/index.json` |

## Prerequisites

- OpenSpec proposal exists at the paths above (read ALL proposal docs before starting)
- Unified shell is built (`docs/xd-playground/unified-shell/`)
- Scenario framework infrastructure is in place (`scenario-loader.js`, `scenarios/index.json`)
- Loan data JSON files exist (`loan-a-reyes.json`, `loan-b-williams.json`) - these are NOT modified
- IA navigation (Option D) is implemented in the shell

## Workflow

### Phase 1: Gather Context

1. **Read ALL proposal documents** - proposal.md, design.md, tasks.md, both spec files
   - Extract the 8-task implementation checklist from tasks.md
   - Extract the 2-entry registry format from design.md
   - Extract the navigation reference map from design.md
   - Extract formal requirements from both spec files
2. **Read the Daily Checkin #4 summary** for decision context
3. **Read current shell implementation** - `docs/xd-playground/unified-shell/unified-shell.js`
   - Understand `activateScenario()` - persona coupling will be REMOVED
   - Understand `loadContent()` - URL parameter propagation stays
   - Understand the scenario picker UI - will be simplified to 2 cards
4. **Read current scenario registry** - `docs/xd-playground/unified-shell/scenarios/index.json`
   - Note current 15 entries (will be reduced to 2)
5. **Read Asset Bar Variant D** - `docs/strategy-exploration/asset-bar/prototype/index.html`
   - Extract the two-section pattern (gray loan summary + collapsible white financial summary)
   - Note the four-chip strip placement
6. **Inventory existing prototype pages** - glob `docs/xd-playground/*/prototype/*.html` and related paths
   - Build a list of loan detail pages that need asset bar and chip updates
   - Build a list of domain dashboards that need table column standardization
   - Build a list of pages with colored fills for grayscale conversion

### Phase 2: Simplify Scenario Registry and Shell (Tasks 1.1-1.4)

#### 2a: Reduce registry to 2 entries (Task 1.1)

Replace the contents of `scenarios/index.json` with exactly 2 entries:

```json
{
  "scenarios": [
    {
      "id": "loan-a",
      "name": "Loan A — Maria Elena Reyes",
      "description": "Re-performing ARM Conventional, 3 warnings, step rate pending",
      "entryUrl": "unified-shell/index.html",
      "role": "All",
      "domain": "Cross-Domain",
      "scenarioFile": "loan-a-reyes"
    },
    {
      "id": "loan-b",
      "name": "Loan B — Marcus T. Williams",
      "description": "65 DPD FHA, 6 warnings, EIL pending, FPI active",
      "entryUrl": "unified-shell/index.html",
      "role": "All",
      "domain": "Cross-Domain",
      "scenarioFile": "loan-b-williams"
    }
  ]
}
```

No `persona` field on entries. Entry URLs point to the shell itself.

#### 2b: Decouple persona from scenario activation (Task 1.2)

In `unified-shell.js`, modify `activateScenario()`:
1. **Remove** the block that reads `scenario.persona` and calls persona-change logic
2. **Keep** the scenario badge display (show loan name and "Active" indicator)
3. **Keep** the `loadContent(scenario.entryUrl, ...)` call
4. **Keep** the `scenarioFile` URL parameter propagation to iframes

The persona picker remains fully independent - the facilitator can optionally select a persona to demonstrate nav filtering.

#### 2c: Simplify scenario picker UI (Task 1.3)

Replace the grouped persona list in the scenario dropdown with two loan cards:
- Each card shows: loan name, borrower name, key loan characteristics (type, status, warning count)
- Clicking a card activates that scenario
- The "Clear" button deactivates the active scenario

#### 2d: Verify loader compatibility (Task 1.4)

Confirm `scenario-loader.js` loads correct JSON when `scenarioFile` is `loan-a-reyes` or `loan-b-williams` without a `persona` URL parameter. The loader should not depend on persona being set.

### Phase 3: Fix Navigation References (Tasks 2.1-2.9)

Update the navigation config in `unified-shell.js` (the `domainsNav` or equivalent structure):

| Nav Item | Action | Reference |
|---|---|---|
| Command Center | Update URL | `Foreclosure/foreclosure-dashboard-queue-based/fc-command-center.html` |
| Service Transfer | Simplify - remove payoff sub-nav | Offboarding dashboard only |
| Escrow | Expand to 2 sub-items | Analysis + Disbursement (Figma-derived pages or placeholders) |
| Cashiering | Set to placeholder | "Prototype not available" |
| Foreclosure | Update URL | `Foreclosure/foreclosure-dashboard-queue-based/case-pipeline.html` |
| Communications | Update URL + fix breadcrumbs | `Foreclosure/foreclosure-dashboard-queue-based/communications.html` |
| Investors | Change target | Investor list page (not detail) |
| Bankruptcy | Set to placeholder | "In progress" |
| Loss Mitigation | Set to placeholder | "In progress" |
| Tax, Insurance, Collateral/Title/Lien | Verify placeholder | "No prototype" |

For the Command Center page, verify the `<title>` element says "Command Center" and not "Command Center - Foreclosure" or similar.

### Phase 4: Standardize Asset Bar to Variant D (Tasks 3.1-3.4)

#### 4a: Extract Variant D pattern (Task 3.1)

From `strategy-exploration/asset-bar/prototype/index.html`, extract:
- **Gray bar (Loan Summary)**: HTML structure and CSS for the top bar showing borrower name, loan number, property address, key identifiers
- **White bar (Financial Summary)**: HTML structure and CSS for the collapsible bottom bar showing UPB, rate, P&I, escrow, total payment, maturity
- **Collapse toggle**: The interaction pattern for showing/hiding the financial summary

#### 4b: Apply to loan detail pages (Task 3.2)

Replace the existing asset bar / loan header on all loan detail pages with the Variant D two-section pattern. Key pages:
- Setup Variants loan detail pages
- Collections loan detail pages
- Foreclosure loan detail pages
- Any other domain loan detail pages

#### 4c: Wire scenario data (Task 3.3)

Add `data-scenario-field` attributes to all asset bar fields:
- `loan.borrowerName`, `loan.loanNumber`, `loan.propertyAddress`
- `loan.upb`, `loan.rate`, `loan.piPayment`, `loan.escrowPayment`, `loan.totalPayment`, `loan.maturity`

#### 4d: Implement collapse toggle (Task 3.4)

Add a click handler (inline or small JS) that toggles the financial summary bar's visibility. Use a chevron icon indicator.

### Phase 5: Implement Four Standardized Chips (Tasks 4.1-4.4)

Add a chip strip above the asset bar on every loan detail page:

```html
<div class="chip-strip">
  <span class="chip" data-scenario-field="loan.chips.loanType">--</span>
  <span class="chip" data-scenario-show="loan.chips.legalStatus" data-scenario-field="loan.chips.legalStatus">--</span>
  <span class="chip" data-scenario-field="loan.chips.dpd">--</span>
  <span class="chip chip-warning" data-scenario-field="loan.chips.warningCount" onclick="toggleWarnings(this)">--</span>
</div>
<div class="warnings-dropdown" style="display:none;">
  <table>
    <tbody data-scenario-list="loan.chips.warnings">
      <tr>
        <td data-scenario-field="code">--</td>
        <td data-scenario-field="description">--</td>
        <td data-scenario-field="severity">--</td>
      </tr>
    </tbody>
  </table>
</div>
```

The legal status chip uses `data-scenario-show` so it hides when the value is empty/falsy.

### Phase 6: Standardize Loans Dashboard Tables (Tasks 5.1-5.3)

Update all domain dashboard loan tables to the 10-column format:

1. Actions (button)
2. SN Loan Number (with last-worked-date as subtext)
3. Loan Type (chip)
4. Warnings
5. Legal Status
6. Recovery Strategy
7. Borrower Name
8. Property State
9. Pool Group Number
10. Investor Name

Remove any columns not in this list. Wire columns to scenario data with `data-scenario-field` attributes where the table uses `data-scenario-list`.

### Phase 7: Grayscale Conversion (Tasks 6.1-6.3)

1. Identify all prototype pages with colored fills/backgrounds
2. Replace colored fills with grayscale equivalents (use grays from the design system: `#f5f5f5`, `#e0e0e0`, `#9e9e9e`, `#616161`, etc.)
3. **Preserve** semantic colors for alerts and warnings (red for critical, amber for warning, blue for info)

### Phase 8: Minor Content Fixes (Tasks 7.1-7.3)

1. Rename "Loan History" / "History" tab label to "Event Log" on all prototype pages
2. Remove duplicate breadcrumbs from the communications hub page
3. Verify REO prototype is current (already merged to main)

### Phase 9: Smoke Test with playwright-cli

After implementation, verify core functionality using `playwright-cli` before the review loop. Read `.claude/skills/playwright-cli/SKILL.md` for full command reference.

#### Prerequisites

- Start local server: `cd docs/xd-playground && python3 -m http.server 8765`

#### Smoke Test Sequence

```bash
playwright-cli open http://localhost:8765/unified-shell/index.html
playwright-cli snapshot

# 1. Verify shell loads, scenario picker has 2 cards
playwright-cli click <scenarios-btn-ref>
playwright-cli snapshot

# 2. Activate Loan A, verify badge and data load
playwright-cli click <loan-a-ref>
playwright-cli snapshot

# 3. Verify persona NOT auto-changed
# 4. Navigate to a loan detail page, verify asset bar + chips in iframe
playwright-cli run-code "async page => {
  const frame = page.locator('iframe#content-frame').contentFrame();
  const hasVariantD = await frame.locator('.variant-d').count();
  const chipCount = await frame.locator('.chip-strip .chip').count();
  return { variantD: hasVariantD > 0, chips: chipCount };
}"

# 5. Clear scenario, verify revert
playwright-cli click <clear-ref>
playwright-cli snapshot

playwright-cli close
```

Use `run-code` with `contentFrame()` for all iframe-hosted prototype checks. Adapt ref IDs from actual snapshots.

If smoke tests fail, fix issues before proceeding to the review loop.

### Phase 10: Review-Remediate Loop (Automated)

After smoke tests pass, run an automated review-remediate loop.

#### Convergence Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `maxCycles` | 5 | Hard ceiling on review-remediate iterations |
| `coverageThreshold` | 95 | Loop stops if overall coverage reaches this percentage |
| `deltaThreshold` | 2 | Loop stops if coverage improved less than this percentage since prior cycle |

#### Loop Execution

Initialize: `cycle = 0`, `priorCoverage = 0`, `exclusionList = []`, `resolvedFindings = []`

**For each cycle** (while `cycle < maxCycles`):

1. **Increment** `cycle`
2. **Launch review subagent** using the Task tool:
   - Read and follow `.cursor/skills/scenario-walkthroughs-review/SKILL.md`
   - Pass: proposal paths, shell JS path, registry path, `cycle` number
   - Pass: `exclusionList` (by-design items to skip)
   - Pass: `resolvedFindings` (for regression detection)
3. **Parse structured output** from the review document's YAML frontmatter:
   - Extract `coverageOverall`, `findings.critical`, `findings.high`, `findings.medium`, `findings.byDesign`
4. **Accumulate exclusions**: add new `BD-NNN` items to `exclusionList`
5. **Compute delta**: `delta = coverageOverall - priorCoverage`
6. **Evaluate termination** (stop if ANY is true):
   - `coverageOverall >= coverageThreshold` → `coverage_met`
   - `delta < deltaThreshold` (and `cycle > 1`) → `plateau`
   - `cycle >= maxCycles` → `max_cycles_reached`
   - `findings.critical == 0 AND findings.high == 0` → `no_critical_findings`
7. **If NOT terminating**: remediate findings (Critical → High → Medium). Track resolved IDs. Update `priorCoverage`. Continue.
8. **If terminating**: generate convergence summary.

#### Convergence Summary

Write to `docs/xd-playground/prototype-reviews/convergence-demo-refactor-<date>.md`.
