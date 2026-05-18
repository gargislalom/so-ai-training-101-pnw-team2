---
applyTo: "**"
---

# Figma Prototype Review

Systematically compares built HTML prototypes against their Figma source designs and produces actionable remediation items.

## Prerequisites

- Figma MCP server authenticated (`plugin-figma-figma`)
- Prototype HTML files already built in `docs/xd-playground/<Domain>/prototype/`
- Figma URL(s) for the source designs

## Workflow

### Phase 1: Inventory the Figma Screens

1. **Parse Figma URL** - extract `fileKey` and `nodeId`
2. **Fetch top-level structure** - call `get_metadata(fileKey, nodeId, depth=1)` to discover all frames/screens
3. **Screenshot each screen** - call `get_screenshot(fileKey, nodeId)` for every top-level frame
4. **Catalog screens** - build a list of every distinct screen, noting:
   - Frame name and ID
   - Screen purpose (inferred from name and content)
   - Position (left-to-right = flow, top-to-bottom = variants/states)

For Figma Make files (`/make/` URLs), also fetch component source via `get_design_context` and `FetchMcpResource` for `.tsx` component URIs to understand interactive elements.

### Phase 2: Inventory the Prototype

1. **List prototype files** - glob `docs/xd-playground/<Domain>/prototype/*.html`
2. **Read each HTML file** - catalog:
   - Page structure (sections, tables, forms, modals)
   - Interactive elements (tabs, buttons, toggles, modals)
   - Navigation links between pages
   - Data displayed (columns, fields, chips, status indicators)

### Phase 3: Screen-by-Screen Comparison

For each Figma screen, compare against the prototype:

#### Structure Check
- Does a corresponding HTML page/section exist?
- Are all major layout sections present (headers, info cards, tables, forms)?
- Do column headers match?
- Are all fields/data points represented?

#### Component Check
- Are chips/badges present with correct variants and colors?
- Do tables have the right columns in the right order?
- Are action buttons present (correct labels, placement)?
- Are form fields present with correct types (text, select, readonly)?

#### Interaction Check
- Are all tab/panel switches implemented?
- Do modals exist for all modal triggers in the design?
- Are edit/view mode toggles working?
- Are expandable/collapsible sections present?
- Do contextual actions exist per status (different actions for different states)?

#### State Check
- Are all screen variants/states represented?
- Do state transitions work (via tabs, buttons, or URL navigation)?
- Are empty states, error states, and loading states present if shown in Figma?

### Phase 4: Generate Review Document

Produce a markdown document at `docs/xd-playground/prototype-reviews/prototype-review-<domain>-<date>.md`.

The document MUST begin with a YAML frontmatter block containing machine-parseable metrics, followed by human-readable markdown analysis.

#### Severity Classification

Classify every finding into exactly one severity level:

| Severity | Criteria | Examples |
|----------|----------|----------|
| **Critical** | Structural gaps - missing screens, sections, major layout elements | Missing page, absent table, no modal implementation |
| **High** | Missing interactions - tabs, modals, toggles, navigation, state transitions | Tab switch not wired, modal trigger absent, edit toggle missing |
| **Medium** | Visual polish - colors, spacing, icon variants, text differences, styling | Wrong icon variant, color mismatch, text wording difference |

#### Structured Output Format

```markdown
---
domain: "<Domain>"
figmaSource: "<URL>"
prototypeLocation: "docs/xd-playground/<Domain>/prototype/"
reviewDate: "<YYYY-MM-DD>"
cycle: <N>
coverageOverall: <percentage>
screens:
  - name: "<Screen Name>"
    figmaFrame: "<frame name>"
    figmaNodeId: "<nodeId>"
    prototypeFile: "<filename>.html"
    coverage: <percentage>
findings:
  critical: <count>
  high: <count>
  medium: <count>
  byDesign: <count>
  total: <count>
---

# Prototype Review: <Domain>

**Reviewed**: <date>
**Figma Source**: <URL>
**Prototype Location**: `docs/xd-playground/<Domain>/prototype/`
**Cycle**: <N>
**Overall Coverage**: <percentage>%

## Coverage Summary

| # | Screen | Figma Frame | Prototype File | Coverage | Notes |
|---|--------|-------------|----------------|----------|-------|
| 1 | Screen Name | Frame Name (`nodeId`) | file.html | X% | ... |

## Findings

### F-001: [Finding title]
- **Severity**: Critical | High | Medium
- **Figma**: `<frame name>` (`<nodeId>`)
- **Prototype**: `<filename>.html` > `<CSS selector or element description>`
- **Description**: [What is missing or incorrect]
- **Action**: [Specific remediation step]

### F-002: [Finding title]
...

## By Design (suppressed)

Items below are acceptable prototype limitations, not fidelity gaps:

- **BD-001**: [Description] — Reason: [why this is acceptable]

## Priority Remediation Items

### Critical (structural gaps)
- [ ] F-001: ...

### High (missing interactions)
- [ ] F-003: ...

### Medium (visual polish)
- [ ] F-005: ...
```

#### Finding ID Convention

- `F-NNN` for actionable findings (sequential within a review)
- `BD-NNN` for "by design" items (prototype limitations, not fidelity gaps)

Findings MUST be ordered by severity: Critical first, then High, then Medium.

#### "By Design" Classification

Classify a finding as "by design" (not a fidelity gap) when:
- Placeholder content replaces rendered content (e.g., PDF placeholder instead of actual document)
- Platform rendering differences (browser font rendering vs. Figma)
- Browser chrome shown in Figma but not applicable to the prototype
- Content that requires a live backend (real data, search results)

When the invoking agent provides an **exclusion list**, skip those items entirely - do not re-report them.

### Phase 5: Execute Remediations (if requested)

If the invoking agent or user requests fixes:

1. Work through remediation items by priority (Critical → High → Medium)
2. For each item, reference the Figma screenshot and metadata for exact specifications
3. Make surgical edits to prototype HTML/CSS/JS files
4. Re-verify each fix against the Figma screenshot

#### Regression Check

When executing remediations in a cycle after cycle 1, compare the current findings against the prior cycle's resolved items. If a previously resolved finding reappears:

- Flag it as `REGRESSION` in the finding description
- Escalate its severity one level (Medium → High, High → Critical)
- Prioritize regressions above same-severity non-regression findings

## Comparison Heuristics

### Column/Field Matching
Compare table column headers and form field labels between Figma text nodes and prototype HTML `<th>`/`<label>` elements. Flag mismatches in naming, ordering, or count.

### Chip/Status Matching
Compare chip text, colors, and variants. The Figma metadata shows `<Chip>` instances - cross-reference with prototype `.chip-*` classes.

### Layout Matching
Compare grid structures. Figma frames with `grid-template-columns` translate to CSS grid or table layouts. Flag mismatches in column count or proportions.

### Action Matching
Compare button labels and placement. Figma `<Button>` instances should have corresponding `<button>` elements in the prototype with matching labels and positions.

## When Invoked as Reviewer Agent

When called from `figma-to-prototype` after build:

1. Accept from the parent agent: Figma URL, domain name, prototype directory path, cycle number, and (optionally) an exclusion list of prior "by design" IDs and a list of previously resolved finding IDs
2. Run the full review workflow (Phases 1-4)
3. Return the **complete review document** including YAML frontmatter so the parent agent can parse `coverageOverall`, `findings` counts, and individual finding details
4. If an exclusion list was provided, do not re-report those items
5. If a resolved-findings list was provided, check for regressions (see Phase 5 Regression Check)
6. The parent agent uses the structured output to evaluate convergence and decide whether to continue
