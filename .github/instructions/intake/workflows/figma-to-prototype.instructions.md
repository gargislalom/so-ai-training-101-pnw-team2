---
applyTo: "**"
---

# Figma to Prototype

Converts Figma designs into HTML prototype pages following xd-playground conventions, then integrates them into the unified shell.

## Tools Available

This skill uses the **Figma for VS Code extension** (installed) and the **Figma MCP server** together:

| Tool | What it provides | When to use |
|---|---|---|
| **Figma MCP** (`plugin-figma-figma`) | `get_design_context`, `get_screenshot`, `get_metadata` | Programmatic access to layout, colors, typography, component structure |
| **Figma for VS Code sidebar** | Live design inspection, layer properties, code suggestions | Visual reference while coding; the user can select layers and see CSS properties in the sidebar |
| **VS Code extension asset download** | One-click asset export to repo | Icons, images, SVGs needed by the prototype |
| **Dev resource links** | Link code files back to Figma components | Post-implementation traceability |

## Prerequisites

- Figma MCP server authenticated (call `mcp_auth` for `plugin-figma-figma` if needed)
- Figma for VS Code extension signed in (user handles this via the extension's sidebar)
- User provides a Figma URL in any format:
  - Design: `https://figma.com/design/:fileKey/:fileName?node-id=X-Y`
  - Prototype/Make: `https://figma.com/make/:fileKey/:fileName` (clickable prototype view)
  - Proto: `https://figma.com/proto/:fileKey/...`
- Extract `fileKey` from the URL path segment after `/design/`, `/make/`, or `/proto/`
- User specifies which domain this belongs to (Collections, Bankruptcy, Foreclosure, REO, etc.) and page type (command-center, dashboard, loan-detail, etc.)

## Clickable Prototypes

When the source is a clickable Figma prototype (URL contains `/make/` or `/proto/`):

1. **Map the full flow** - use `get_metadata` to discover all top-level frames/pages in the file, not just a single node. Each frame typically represents a distinct screen in the clickable prototype.
2. **Fetch every screen** - call `get_design_context` and `get_screenshot` for each frame to capture the complete user journey.
3. **Preserve navigation** - identify click targets and their destinations from the prototype flow. Reproduce these as `<a href="...">` links or `onclick` handlers between the generated HTML pages.
4. **Identify interactive states** - look for hover states, modals, expanded panels, and toggled views. Build these using the same patterns as existing prototypes (CSS classes toggled via JS, modal overlays with `modals.css`/`modals.js`). Be very thorough in making sure all states are understood.
5. **One HTML file per screen** - each distinct screen in the Figma flow becomes a separate `.html` file, linked together to recreate the clickable walkthrough.

### Figma Layout Convention

The XD team follows a spatial convention when arranging screens in Figma:

- **Left-to-right = interaction flow** (e.g., list → detail → edit → confirmation)
- **Top-to-bottom = states/variants** of the same screen (e.g., empty state, loaded state, error state, expanded panel)

Use this spatial arrangement to infer navigation links between pages and to identify interactive states that should be toggled via JS within a single page.

### Multiple Figma Versions

When multiple Figma files exist for the same domain or feature (e.g., an original and an updated version):

- Ask the user which is the most recent / authoritative
- Default to the most recent version unless the user specifies otherwise
- Note features present in the newer version that were absent in the older (these are likely the intended design direction)

## Workflow

### Phase 1: Gather Context

1. **Parse Figma URL** - extract `fileKey` and `nodeId`
2. **Ask the user** (if not already provided):
   - Domain name (e.g., `Escrow`, `Title`)
   - Page purpose (command-center, dashboard, loan-detail, custom)
   - Where in the unified shell navigation this page belongs (Collections context, Servicing context, or Shared)
   - Nav group (existing group label or new top-level item)
3. **Fetch design via Figma MCP**:
   - `get_design_context(fileKey, nodeId)` for structure, layout, colors, typography
   - `get_screenshot(fileKey, nodeId)` for visual reference
   - If truncated: `get_metadata(fileKey, nodeId)` then fetch child nodes individually
4. **Prompt the user** to open the same Figma file in the VS Code sidebar for live inspection. They can select layers to see exact CSS properties and download assets directly into the repo while you build the page.

### Phase 1b: Check for Existing Prototypes

Before building from scratch, check whether a prototype already exists for this domain:

1. Look for existing HTML pages in `docs/xd-playground/<Domain>/prototype/`
2. If found, examine the structure - reuse layout patterns, navigation, and any built-out functionality as a starting point
3. Layer Figma-sourced styling, data, and missing flows on top of the existing prototype
4. When both a grayscale prototype and a Figma design exist for the same feature, ask the user which is authoritative for layout vs. content. Grayscale prototypes may cover basic navigation but lack deeper flows (uploads, approvals, multi-step interactions).

### Phase 2: Build the Prototype Page

Create the HTML file at `docs/xd-playground/<Domain>/prototype/<page-name>.html`.

#### Required structure (follow existing pattern exactly):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Page Title] - [Domain] | SNSC Loan Servicing Platform</title>
    <link href="https://fonts.googleapis.com/css2?family=Sofia+Sans:wght@300;400;500&family=Sofia+Sans+Extra+Condensed:wght@400;500&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="shell.css">
    <!-- Add command-center.css, wireframe.css, etc. as needed -->
</head>
<body>
    <!-- app-header: hidden by unified shell when loaded in iframe -->
    <header class="app-header">...</header>
    <div class="app-shell">
        <!-- app-sidebar: hidden by unified shell -->
        <aside class="app-sidebar" id="appSidebar">...</aside>
        <main class="main-content">
            <!-- PAGE CONTENT HERE -->
        </main>
    </div>
    <script src="shell.js"></script>
    <script src="/unified-shell/scenario-loader.js"></script>
</body>
</html>
```

#### Key rules:

- **Always include** `shell.css` + `shell.js` (copy from an existing domain prototype if the domain is new)
- **Always include** `scenario-loader.js` via absolute path so scenarios work
- **Translate** Figma layout into the existing CSS variable system (`--spacing-*`, `--text-primary`, `--bg-paper`, `--primary-dark`, `--teal`, etc.) found in `styles.css`
- **Use Material Icons** (`<span class="material-icons">icon_name</span>`) - already loaded via Google Fonts
- **Font family**: Sofia Sans (already loaded via Google Fonts link)
- **Do NOT** use React, Tailwind, or any framework - output is static HTML/CSS/JS
- **Inline styles** or `<style>` blocks are acceptable for page-specific styling (follow existing pages)
- Pages must render standalone AND inside the unified shell iframe

### Phase 3: Add Shared Assets (if new domain)

If the domain directory doesn't exist yet:

1. Create `docs/xd-playground/<Domain>/prototype/`
2. Copy `shell.css` and `shell.js` from `docs/xd-playground/Collections/prototype/` (these are identical across domains)
3. Create a `styles.css` with the shared CSS variables (copy from Collections or Bankruptcy)
4. Optionally create an `index.html` redirect: `<meta http-equiv="refresh" content="0;url=<default-page>.html">`

### Phase 4: Register in Unified Shell

Edit `docs/xd-playground/unified-shell/unified-shell.js`:

1. Find the appropriate nav array (`collectionsNav`, `servicingNav`, or `sharedNav`)
2. Add or update an entry following this structure:

**Top-level item (new domain):**
```javascript
{ label: 'Domain Name', icon: 'material_icon_name', children: [
  { label: 'Page Name', href: '/<Domain>/prototype/<page>.html', breadcrumb: ['Domain', 'Page Name'] }
]}
```

**Child of existing group:**
```javascript
{ label: 'Page Name', href: '/<Domain>/prototype/<page>.html', breadcrumb: ['Parent', 'Page Name'] }
```

Paths must be **root-absolute** (start with `/`), matching the pattern of serving `docs/xd-playground/` as web root.

### Phase 5: Assets

For icons, images, or SVGs referenced in the Figma design:

1. **Prefer Material Icons** - if the Figma design uses an icon that has a Material Icons equivalent, use `<span class="material-icons">icon_name</span>` (already loaded)
2. **Extension download** - for custom assets not in Material Icons, ask the user to select the layer in the Figma VS Code sidebar and use the one-click download to save it into `docs/xd-playground/<Domain>/prototype/assets/`
3. **MCP asset URLs** - if the Figma MCP returns `localhost` asset URLs, use those directly during development

### Phase 6: Validate

1. Serve locally: `cd docs/xd-playground && python3 -m http.server 8765`
2. Open `http://localhost:8765/unified-shell/index.html`
3. Navigate to the new page via sidebar - verify it loads in the iframe
4. Verify the shell hides the page's own header/sidebar (injected CSS)
5. If the page has `data-scenario-*` attributes, test with an active scenario

### Phase 7: Review-Remediate Loop (Automated)

After the prototype is built and validated, run an automated review-remediate loop that converges toward Figma fidelity and self-terminates.

#### Convergence Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `maxCycles` | 5 | Hard ceiling on review-remediate iterations |
| `coverageThreshold` | 90 | Loop stops if overall coverage reaches this percentage |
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
   - Read and follow `.cursor/skills/figma-prototype-review/SKILL.md`
   - Pass: Figma URL, domain name, prototype path, `cycle` number
   - Pass: `exclusionList` (by-design items to skip)
   - Pass: `resolvedFindings` (for regression detection)
   - If this is the final cycle (`cycle == maxCycles`), indicate termination reason `max_cycles_reached` so the reviewer can note it in the output

3. **Parse structured output** from the review document's YAML frontmatter:
   - Extract `coverageOverall`, `findings.critical`, `findings.high`, `findings.medium`, `findings.byDesign`
   - Extract individual finding IDs and severities from the findings section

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

If the review document lacks YAML frontmatter (e.g., the review agent produced prose-only output), fall back to:
- Search for "Overall Coverage: X%" in the document text
- Count lines starting with `### F-` to estimate total findings
- Count lines containing "Critical" / "High" / "Medium" for severity breakdown
- Log a warning that structured parsing failed and proceed with best-effort values

#### Convergence Summary

After the loop terminates, write a convergence summary to `docs/xd-playground/prototype-reviews/convergence-<domain>-<date>.md`:

```markdown
# Convergence Summary: <Domain>

**Date**: <YYYY-MM-DD>
**Figma Source**: <URL>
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

### Phase 8: Link Back to Figma (optional)

If the team uses dev resource links, the user can add a link from the Figma component back to the created HTML file via the Figma for VS Code extension. This keeps design-to-code traceability.

## Reference: Existing Domain Layout

```
docs/xd-playground/
├── Collections/prototype/    # dashboard, command-center, loan detail, variants
├── bankruptcy/prototype/     # command-center, loans-dashboard, loan-details + variants
├── Foreclosure/prototype/    # command-center, dashboard, scenarios
├── REO/Master Prototype/     # dashboard
├── Loss-Mitigation/          # case dashboard
├── Payment-Posting/          # dashboard
├── Setup-Variants/           # command-center
├── Escrow/, Investor/, Title/ # stubs / early prototypes
└── unified-shell/            # shell + scenarios
```

## Reference: CSS Variables (from styles.css)

Common variables used across all prototypes:
- `--font-family: 'Sofia Sans', sans-serif`
- `--primary-dark: #1a3a5c` (dark navy)
- `--teal: #00897B`
- `--bg-paper: #ffffff`
- `--bg-default: #f5f5f5`
- `--text-primary: rgba(0,0,0,0.87)`
- `--text-secondary: rgba(0,0,0,0.60)`
- `--spacing-1` through `--spacing-5` (4px increments)

## Reference: Shell Chrome Hidden by Iframe Injection

The unified shell injects CSS into iframe pages to hide:
- `.app-header, .app-bar`
- `.app-sidebar, .left-sidebar, #appSidebar, #leftSidebar`
- `.page-header-breadcrumb, .page-breadcrumb-header`

So prototype pages include these elements for standalone use, but they disappear inside the shell.
