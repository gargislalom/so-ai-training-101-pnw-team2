---
applyTo: "**"
---

Generate a human-readable changelog from recent merged pull requests in the intake repository. This changelog targets non-technical leadership stakeholders (Kari, Prekshya, program leads) who need visibility into intake process changes without reading PRs or code diffs.

The changelog is a single append-only file at `docs/CHANGELOG.md`. New entries are prepended (newest at top) so readers always see the latest changes first.

Style follows [Common Changelog](https://common-changelog.org) principles: write for humans, use imperative mood, communicate impact, merge related changes, remove noise.

---

## Step 1: Ask the User for Date Range

**You MUST ask this question before proceeding. Do not assume a default.**

> What date range should this changelog cover? For example:
> - "Since last Friday"
> - "Feb 1 to today"
> - "Last 2 weeks"

Wait for the user's answer before continuing.

---

## Step 2: Check Existing Changelog

Read `docs/CHANGELOG.md` if it exists. Note the most recent entry date to avoid duplicating PRs already captured in a previous run.

If the file doesn't exist, create it with this header:

```markdown
# Changelog

A running log of changes to the intake repository, written for non-technical stakeholders. Newest entries appear first.

Style: [Common Changelog](https://common-changelog.org)

---
```

---

## Step 3: Gather PR Data

Use the GitHub CLI to fetch merged PRs:

```bash
gh pr list --repo <GITHUB_ORG>/intake --state merged --limit 50 --json number,title,body,mergedAt,author,headRefName
```

Note: `headRefName` gives the branch name.

Filter to the requested date range. Exclude any PRs already covered by an existing changelog entry.

If the `gh` CLI is not available or fails, ask the user to provide PR numbers or descriptions manually.

---

## Step 4: Generate Changelog Entry

Create a single dated entry block to prepend to the file.

### Categories

Use these categories in this order (per Common Changelog):
- **Changed** - Changes to existing functionality, processes, or templates
- **Added** - New functionality, documents, prototypes, or tools
- **Removed** - Removed functionality or documents
- **Fixed** - Bug fixes, corrections, cleanups

Omit empty categories.

### Entry Format Per Change

Each change entry follows this structure:

```
- `YYYY-MM-DD HH:MM` | `branch-name` | PR #NNN — *PR Title (summarized)* — Imperative-mood description of what changed and why it matters ([#NNN](url)) (Author)
```

**Format rules:**
- **Date/time first**: Merge timestamp in `YYYY-MM-DD HH:MM` UTC
- **Branch name**: The head branch name from the PR
- **PR number and title**: PR # and title; summarize long titles to ~10 words
- **Entry**: Imperative mood verb-led description focused on impact, not implementation
- **Reference link**: Link to the PR on GitHub
- **Author**: Person who merged it

**Consolidation**: Merge related PRs into a single entry when they represent iterations on the same work. List all PR numbers in the reference. Use the latest merge timestamp.

### Section Format

```markdown
## [Start Date] — [End Date]

_[1-2 sentence summary of the period's theme.]_

### Changed

- `2026-02-12 22:56` | `docs/prd-template-updates` | PR #149 — *Evolve PRD template with Q&A and alignment checks* — Add cross-reference checks between requirements, prioritization, and scope sections so reviewers catch inconsistencies ([#149](https://github.com/<GITHUB_ORG>/intake/pull/149)) (Ying Lu)

### Added

- `2026-02-10 16:26` | `feature/migration-analysis` | PR #122 — *AutomatedProcessing migration analysis* — Document migration plans for 35 legacy batch jobs with complexity assessments and phased priority ([#122](https://github.com/<GITHUB_ORG>/intake/pull/122)) (Tristan Leonard)

---
```

### Writing Guidelines (Common Changelog)

- **Imperative mood**: Start entries with a present-tense verb (Add, Update, Fix, Remove, Document, Restructure)
- **Self-describing**: Each entry must make sense without the category heading
- **Impact over implementation**: Focus on "what changed for the reader" not technical details
- **Remove noise**: Skip housekeeping PRs (formatting, dotfile changes, minor dependency bumps) unless they affect team workflow
- **Merge related changes**: Consolidate multiple iterations into one entry with multiple PR references
- **One line per change**: Keep entries scannable; link to the PR for details
- **No verbatim PR titles**: Rephrase to be human-readable if the title is jargon-heavy or unclear

---

## Step 5: Present and Append

Present the new changelog entry to the user for review. Once approved:

1. Read the current `docs/CHANGELOG.md`
2. Insert the new entry block immediately after the file header (before any existing entries)
3. Write the updated file

This keeps the changelog in reverse chronological order with no duplicates.
