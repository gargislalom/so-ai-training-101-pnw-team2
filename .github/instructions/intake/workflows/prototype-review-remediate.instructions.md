---
applyTo: "**"
---

# Prototype Update-Review-Remediate Loop

Iterative loop: implement changes, review via code analysis + live browser testing, remediate gaps, repeat.

## Prerequisites

- A local HTTP server serving `docs/xd-playground/` (start one if not running)
- `playwright-cli` available globally (use `required_permissions: ["all"]` for sandbox bypass)
- An OpenSpec change with `proposal.md` and `tasks.md` defining requirements
- Reference prototype files and CSV inventory in the repo

## Execution Flow

```
┌─────────────────────┐
│ 1. Build Checklist   │ ← from proposal, tasks, transcript, CSV, screenshots
├─────────────────────┤
│ 2. Implement Changes │ ← make the code changes per tasks.md
├─────────────────────┤
│ 3. Code Review       │ ← read modified files, compare against reference prototypes
├─────────────────────┤
│ 4. Browser Test      │ ← playwright-cli: open page, eval DOM, verify content
├─────────────────────┤
│ 5. Score Alignment   │ ← pass/fail each checklist item, compute %
├─────────────────────┤
│ 6. Remediate         │ ← fix failing items
├─────────────────────┤
│ 7. Loop (max 5)      │ ← repeat 3-6 until ≥95% or max iterations
└─────────────────────┘
```

## Step 1: Build the Review Checklist

Read source documents and extract every verifiable requirement:

1. `openspec/changes/<change-id>/proposal.md`
2. `openspec/changes/<change-id>/tasks.md`
3. Transcript VTT files referenced in the proposal
4. `xd-playground/prototype-inventory.csv`
5. `docs/strategy-exploration/prototypes/shared-features-sessions/*`
6. Any screenshots, documents or context provided

Group items by: Scenario Data, Page Structure, Navigation, Content Fidelity, Visual.

## Step 2: Implement Changes

Work through `tasks.md` sequentially. For each task:
1. Read the reference prototype file specified
2. Extract the relevant HTML structure
3. Apply changes to the target file
4. Verify the change compiles/parses (valid HTML/JSON)

## Step 3: Code Review (Static)

Use parallel subagents to:
1. **Read modified files** and compare against reference prototypes field-by-field
2. **Check data bindings** — every `data-scenario-field` maps to an existing JSON path
3. **Compare page structure** — not just column headers, but section ordering, alert presence, conditional content
4. **Verify file references** — every href/src points to an existing file with substantive content (not a stub)

**Critical**: Check whether the loaded page is the CORRECT page (same content as the CSV reference), not just whether A page loads. Compare line counts, key structural elements, and content sections.

## Step 4: Browser Testing (Playwright CLI)

Always use `playwright-cli` (NOT MCP playwright). Always use `required_permissions: ["all"]`.

**IMPORTANT**: Read the dedicated test plan file FIRST before running tests:
`openspec/changes/<change-id>/playwright-test-plan.md`

This file contains the complete, transcript-sourced test suite with every verifiable assertion (122+ tests), organized by page and tab with transcript timestamps. Use it as the authoritative source for browser assertions.

If no dedicated test plan exists, fall back to the generic examples below.

```bash
# Start server
cd docs/xd-playground && python3 -m http.server 8765 &

# Test directly (bypass iframe complexity)
playwright-cli open "http://localhost:8765/unified-shell/loan-detail-a.html?scenario=loan-a&scenarioFile=loan-a-williams"

# Check rendered content
playwright-cli eval "Array.from(document.querySelectorAll('.chip-strip .chip')).map(c => c.textContent.trim())"
playwright-cli eval "Array.from(document.querySelectorAll('#loan-tasks th')).map(h => h.textContent.trim())"
playwright-cli eval "!!document.querySelector('.intx-summary-strip')"

# Check conditional content
playwright-cli eval "document.querySelector('.arm-rate-details-section')?.style.display"

# Check data injection
playwright-cli eval "document.querySelector('[data-scenario-field=\"loan.loanNumber\"]')?.textContent"

# Test scenario B
playwright-cli goto "http://localhost:8765/unified-shell/loan-detail-b.html?scenario=loan-b&scenarioFile=loan-b-reyes"

# Close when done
playwright-cli close
```

**Key tests per iteration:**
- Chip strip values match expected
- Tab column headers match reference prototype (test EVERY tab, not just a few)
- Stats bars present where expected
- Conditional sections visible/hidden per loan type
- Data values injected correctly from JSON
- Alerts present/absent per loan type
- Sub-tab navigation renders where expected
- Grayscale applied consistently
- Documents tab has NO iframe, NO nested loan page
- Event Log has Summary column with rich HTML (br, span)
- All column headers match transcript feedback (Tasks: 9 cols, Interactions: 11 cols, Contacts: 13 cols, Event Log: 6 cols)

## Step 5: Score Alignment

Calculate: `(passing_items / total_items) * 100`

Report format:
```
## Iteration N — Score: XX%

### PASS (N items)
- [x] Item

### FAIL (N items)
- [ ] Item — **Issue**: what's wrong — **Fix**: what to do

### Alignment: XX% (target: 95%)
```

## Step 6: Remediate

For each FAIL:
1. Identify file and location
2. Make minimal fix
3. Verify fix doesn't break passing items

## Step 7: Loop Decision

- Score >= 95%: DONE
- Iteration < 5: go to Step 3
- Iteration = 5: report final score with remaining gaps

## Anti-Patterns
- Whenever we need to fix discrepancies that exist in the source prototypes but have not been reflected in the unified prototype, go back to the source prototype and exactly replicate the necessary functionality. Use the source prototype mapping document `xd-playground/prototype-inventory.csv` to find the correct path to the source prototype to replicate the functionality. Under no circumstances break existing correct functionality in the unified prototype. Make take great care of any changes that might break anything else in the prototype.
- Don't skip browser testing — code review alone misses rendering/wiring issues
- Don't check just "does a page load" — verify it's the RIGHT page with the RIGHT content
- Don't assume same structure for Loan A and Loan B — they have different sections
- Don't count placeholder stubs as matching content — compare against reference prototype line counts and sections
- Always compare against the specific reference prototype file from the CSV, not a generic "looks right"
- Use `playwright-cli eval` for DOM checks, not just `playwright-cli snapshot` (snapshots miss hidden elements and data values)
- Don't test only "happy path" tabs — test EVERY tab mentioned in the transcript, including those confirmed working (they can regress)
- Don't trust iframe content without checking what it loads — an iframe loading a full standalone prototype renders a nested page-within-a-page (this is how the Documents tab bug was missed)
- Don't check only column headers — verify row data exists, stats strips are populated, and action buttons are present
- Don't skip the test plan file — if `playwright-test-plan.md` exists in the change directory, it is the authoritative test source (not the inline examples in tasks.md)
- Do not claim that you have implemented something correctly when it is not correct. Make sure it's tested thoroughly and reviewed.
Strictly and carefully.
