---
applyTo: "**"
---

# Scenario Builder

Creates a new scenario for the xd-playground unified prototype shell, following the established JSON-driven data injection pattern.

## Prerequisites

- The scenario framework is already in place (`docs/xd-playground/unified-shell/scenarios/` and `scenario-loader.js`)
- Target prototype pages exist (or will be created alongside the scenario)

## Workflow

### Phase 1: Gather Scenario Definition

Ask the user for (or infer from context):

1. **Scenario ID** - kebab-case identifier (e.g., `loan-a-escrow`)
2. **Name** - human-readable (e.g., "Loan A — Escrow Analysis")
3. **Description** - one-sentence walkthrough summary
4. **Domain** - which domain (Collections, Bankruptcy, Foreclosure, etc.)
5. **Role** - user persona (e.g., "Asset Manager", "Escrow Specialist")
6. **Entry URL** - first page the scenario navigates to (root-absolute path). For the simplified 2-loan demo, entry URLs point to the shell itself (`unified-shell/index.html`).
7. **Scenario File** - if this scenario shares data with other entries, specify the existing JSON filename (without `.json` extension); otherwise omit to create a new standalone file
8. **Page flow** - sequence of pages the user walks through
9. **Data requirements** - what fields need to be populated on each page

**Note**: As of the April 2, 2026 refactor, scenarios no longer couple to personas. The `persona` field has been removed from registry entries. The facilitator selects persona independently via the persona picker if they want to demonstrate nav filtering.

### Reference Loan Pattern

When a scenario shares data with other scenarios (same loan, different persona/entry point):

- Use the `scenarioFile` field in the registry entry to reference a shared JSON data file
- Multiple registry entries can reference the same JSON file (e.g., both loan scenarios use their respective data files)
- Each entry has its own `entryUrl` for context-specific starting points
- The current shared data files are:
  - `loan-a-reyes` — Loan A (Maria Elena Reyes, re-performing ARM Conventional)
  - `loan-b-williams` — Loan B (Marcus T. Williams, 65 DPD FHA)
  - `cross-loan-supervisor` — both loans for portfolio views

### Variant-Based Scenarios

When building scenarios for a domain with loan type variants (HELOCs, DSI, Conventional, FHA, VA, etc.):

- Create one representative scenario per variant rather than exhaustive coverage
- Each variant scenario uses the same page flow but different loan data reflecting that product type
- Use a naming convention: `<domain>-<variant>` (e.g., `foreclosure-heloc`, `foreclosure-conventional`)
- Choose the most illustrative example for each variant

### Scenario Volume

The current scenario selector displays loan cards (2 entries as of the April 2 refactor: Loan A and Loan B). If the team defines additional loans in the future, the UI may need to be extended, but that is a separate effort outside the scope of scenario creation.

### Phase 2: Create Scenario JSON

Create `docs/xd-playground/unified-shell/scenarios/<scenario-id>.json` (or add data to an existing shared file if using the reference loan pattern).

#### Structure:

```json
{
  "loan": {
    "loanNumber": "0000012345",
    "borrowerName": "Maria Elena Reyes",
    "loanType": "Conventional ARM",
    "status": "Current",
    "upb": "$187,420.00",
    "chips": {
      "loanType": "Conventional",
      "dpd": "Current",
      "warningCount": "3",
      "warnings": [
        { "code": "SRCH", "description": "Step Rate Change Pending", "severity": "info" }
      ]
    }
  },
  "commandCenter": {
    "taskCount": "3",
    "tasks": [
      { "title": "Step Rate Notice", "priority": "High", "href": "/path/to/page.html" }
    ]
  },
  "loanDetail": {
    "overview": { ... },
    "balancesPayments": { ... },
    "escrowTaxInsurance": { ... },
    "contacts": { ... },
    "eventLog": [ ... ]
  },
  "dashboard": { "loanCount": "1" },
  "loanList": [
    {
      "loanNumber": "0000012345",
      "borrowerName": "Maria Elena Reyes",
      "href": "/path/to/detail.html?scenario=<id>&loan=0000012345"
    }
  ]
}
```

#### Key rules:

- **Top-level keys** map to page contexts (dashboard, loanList, loanDetail, or custom keys)
- **`loanList`** is an array for table rows; each item needs an `href` with `?scenario=<id>&loan=<number>`
- **`loanDetail`** is an object keyed by loan number; the loader copies the matching entry to `data.currentLoan`
- All values must be **strings** (the loader sets `textContent`, not parsed values)
- Generate **realistic sample data** with plausible amounts, valid date formats (MM/DD/YYYY)

### Phase 3: Register in Index

Edit `docs/xd-playground/unified-shell/scenarios/index.json` and add an entry:

```json
{
  "id": "<scenario-id>",
  "name": "<Scenario Name>",
  "description": "<one-sentence description>",
  "entryUrl": "unified-shell/index.html",
  "role": "All",
  "domain": "<Domain>",
  "scenarioFile": "<shared-data-filename-without-json>"
}
```

- `entryUrl` typically points to the shell itself; the facilitator navigates from there
- `scenarioFile` is optional. When present, the loader fetches this file instead of `<id>.json`. Omit if this scenario has its own dedicated JSON file named `<id>.json`.
- No `persona` field - personas are decoupled from scenarios as of the April 2 refactor

### Phase 4: Wire Data Attributes into HTML Pages

For each page in the scenario flow, add `data-scenario-*` attributes to HTML elements.

#### Attribute reference:

| Attribute | What it does | Use on |
|---|---|---|
| `data-scenario-field="path"` | Sets `textContent` from JSON path | Any element (span, td, h2, p, etc.) |
| `data-scenario-href="path"` | Sets `href` from JSON path | `<a>` and `<tr>` links |
| `data-scenario-list="path"` | Clones first `<tr>` as template, generates rows from array | `<tbody>` element |
| `data-scenario-show="path"` | Shows element when JSON path resolves truthy; hides otherwise | Conditional chips, alerts |
| `data-scenario-hide="path"` | Hides element when JSON path resolves truthy; shows otherwise | Elements to suppress |
| `data-scenario-class="path"` | Adds CSS class from JSON path value | Elements needing state-based styling |

#### JSON path syntax:

- Dot notation: `loan.borrowerName`, `dashboard.loanCount`
- Bracket indexing: `commandCenter.tasks[0].title`
- For loan detail pages with `?loan=` param: use `currentLoan.*` paths

#### Example - loan header with chips:

```html
<span data-scenario-field="loan.borrowerName">John Doe</span>
<span class="chip" data-scenario-field="loan.chips.loanType" data-scenario-class="loan.chips.loanTypeClass">--</span>
<span class="chip" data-scenario-show="loan.chips.legalStatus" data-scenario-field="loan.chips.legalStatus">--</span>
<span class="chip" data-scenario-field="loan.chips.dpd" data-scenario-class="loan.chips.dpdClass">--</span>
<span class="chip" data-scenario-field="loan.chips.warningCount">--</span>
```

#### Example - table with list:

```html
<tbody data-scenario-list="loanList">
  <tr>
    <td><a data-scenario-field="loanNumber" data-scenario-href="href">--</a></td>
    <td data-scenario-field="borrowerName">--</td>
    <td data-scenario-field="dpd">--</td>
  </tr>
</tbody>
```

#### Include the loader:

Every page using `data-scenario-*` attributes must include:

```html
<script src="/unified-shell/scenario-loader.js"></script>
```

Place at end of `<body>`, after other scripts.

### Phase 5: Verify Backward Compatibility

Pages must render correctly WITHOUT `?scenario=`:

- Use reasonable placeholder text as default content
- The loader only runs when `?scenario=` is present
- Existing links/navigation must still work without scenario params

### Phase 6: Test with playwright-cli

Use `playwright-cli` for browser verification. Read `.claude/skills/playwright-cli/SKILL.md` for full command reference.

1. Start local server: `cd docs/xd-playground && python3 -m http.server 8765`
2. Run verification sequence:

```bash
playwright-cli open http://localhost:8765/unified-shell/index.html
playwright-cli snapshot

# Select the new scenario from the loan cards
playwright-cli click <scenarios-btn-ref>
playwright-cli snapshot
playwright-cli click <new-scenario-card-ref>
playwright-cli snapshot

# Verify data populates on the landing page (check scenario badge)

# Walk through page flow - verify data on each page via iframe
playwright-cli run-code "async page => {
  const frame = page.locator('iframe#content-frame').contentFrame();
  const fields = await frame.locator('[data-scenario-field]').count();
  return { injectedFields: fields };
}"

# Navigate to each page in the flow, snapshot and verify
playwright-cli click <nav-item-ref>
playwright-cli snapshot

# Clear scenario - verify pages revert to static content
playwright-cli click <clear-ref>
playwright-cli snapshot

# Load page directly without ?scenario= - verify standalone rendering
playwright-cli run-code "async page => {
  const frame = page.locator('iframe#content-frame').contentFrame();
  await frame.goto('http://localhost:8765/<page-path>');
  return await frame.locator('body').textContent();
}"

playwright-cli close
```

Use `run-code` with `contentFrame()` for all iframe-hosted prototype checks. Adapt ref IDs from actual snapshots.

## Reference: File Layout

```
unified-shell/
├── scenario-loader.js              # Shared loader
├── scenarios/
│   ├── index.json                  # Registry - add your entry here
│   ├── loan-a-reyes.json           # Loan A shared data (7 entries)
│   ├── loan-b-williams.json        # Loan B shared data (7 entries)
│   ├── cross-loan-supervisor.json  # Cross-loan portfolio view
│   ├── <your-scenario-id>.json     # Standalone scenario data (if not shared)
│   └── README.md                   # Framework documentation
```

## Reference: Loader Internals

The `scenario-loader.js` IIFE:
1. Reads `?scenario=<id>` from URL; exits early if absent
2. Reads `?scenarioFile=<name>` if present; falls back to `<id>` for filename
3. Fetches `/unified-shell/scenarios/<resolvedFile>.json`
4. If `?loan=<number>` is present, copies `loanDetail[number]` to `data.currentLoan`
5. Applies `data-scenario-field` (sets `textContent`)
6. Applies `data-scenario-href` (sets `href`)
7. Applies `data-scenario-list` (clones template row per array item)
8. Applies `data-scenario-show` (toggles visibility based on truthy path)
9. Applies `data-scenario-hide` (hides element when path is truthy)
10. Applies `data-scenario-class` (adds CSS class from JSON path value)

The unified shell (`unified-shell.js`) appends `?scenario=<id>&scenarioFile=<file>` to iframe URLs when a scenario is active via `loadContent()`. Persona selection is independent - the facilitator uses the persona picker separately if they want to demonstrate nav filtering.
