---
applyTo: "**"
---

# Sync domain TDD to Confluence

Synchronize a domain Technical Design Document from `docs/domains/{domain-slug}/tech-design.md` to Confluence (<CONFLUENCE_SPACE>), as a child page under the domain backlog page titled **Tech Design: {Domain}**.

## When to use

- After local `tech-design.md` is reviewed and approved
- When updating an existing Confluence Tech Design page from git

## How to run

Tell the agent, for example:

- **Sync the Bankruptcy TDD to Confluence**
- **Update the Escrow Tech Design page from `docs/domains/escrow/tech-design.md`**

## Authoritative workflow

Follow **Phase 7: Confluence Sync** in the **`domain-tech-design`** skill (`.cursor/skills/domain-tech-design/SKILL.md`):

- Atlassian MCP: `searchConfluenceUsingCql`, `createConfluencePage` or `updateConfluencePage`
- Replace Mermaid blocks with GitHub section links (Confluence does not render Mermaid)
- Required **Canonical version** lines (header short form + end-of-page footer) per that skill, matching published pages such as [Tech Design: Escrow](https://<JIRA_INSTANCE>/wiki/spaces/<CONFLUENCE_SPACE>/pages/823623682/Tech+Design+Escrow)

## Related

- Generate or refresh the TDD from Confluence backlog: `/generate-domain-tech-design` (`.cursor/commands/generate-domain-tech-design.md`)
