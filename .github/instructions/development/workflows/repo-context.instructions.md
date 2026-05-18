---
applyTo: "**"
---

**Purpose**

Load distilled repository context when developing features that integrate with other <GITHUB_ORG> services. Fetches the target repo's `LLM_CONTEXT.md` directly via GitHub CLI.

**Guardrails**

- Only load context when actively integrating with that repository
- Do not load multiple repo contexts simultaneously (token efficiency)
- Use for understanding contracts/interfaces, not implementation details

**Fallback Chain**

Try sources in order until one succeeds:

1. **`LLM_CONTEXT.md`** (preferred) - Distilled, LLM-optimized context
2. **Swagger/OpenAPI spec** - API contracts and models only
3. **`README.md`** - Basic project overview
4. **`package.json`** - Minimal metadata (name, description, dependencies)

**Steps**

1. Parse the repository name and optional branch from command arguments:
   - Format: `{repo-name}` or `{repo-name}/{branch}`
   - Accept with or without `service-` prefix (e.g., `investor` or `service-investor`)
   - If no branch specified, use the repo's default branch
   - Examples: `service-investor`, `service-investor/feature/new-api`, `cdk-package-common/develop`

2. Try `LLM_CONTEXT.md` first:
   ```bash
   # Without branch (uses default)
   gh api repos/<GITHUB_ORG>/{repo-name}/contents/LLM_CONTEXT.md \
     --jq '.content' | base64 -d
   
   # With specific branch
   gh api repos/<GITHUB_ORG>/{repo-name}/contents/LLM_CONTEXT.md?ref={branch} \
     --jq '.content' | base64 -d
   ```

3. If not found, try Swagger spec:
   ```bash
   gh api repos/<GITHUB_ORG>/{repo-name}/contents/swagger.json?ref={branch} \
     --jq '.content' | base64 -d
   ```
   Or check common locations: `docs/swagger.json`, `openapi.yaml`, `api/swagger.json`

4. If no Swagger, try README:
   ```bash
   gh api repos/<GITHUB_ORG>/{repo-name}/contents/README.md?ref={branch} \
     --jq '.content' | base64 -d
   ```

5. Last resort - package.json for basic metadata:
   ```bash
   gh api repos/<GITHUB_ORG>/{repo-name}/contents/package.json?ref={branch} \
     --jq '.content' | base64 -d
   ```

6. Display result with source and branch indicator:
   ```
   📦 Loading context for {repo-name} @ {branch}...
   Source: LLM_CONTEXT.md ✓ (or: Swagger ⚡ | README 📖 | package.json 📋)
   
   [Display content]
   ```

7. If all fallbacks fail, list repos with available context:
   ```bash
   gh api search/code?q=filename:LLM_CONTEXT.md+org:<GITHUB_ORG> \
     --jq '.items[].repository.name' | sort -u
   ```

5. Highlight relevant sections based on current development context:
   - If working on API integration → emphasize endpoints and contracts
   - If working on event handling → emphasize events published/consumed
   - If importing types → emphasize exports and models

**Usage Examples**

```
/repo-context service-investor                     # Uses default branch
/repo-context service-investor/main                # Explicit main branch
/repo-context service-investor/feature/new-api     # Feature branch
/repo-context cdk-package-common/develop           # Develop branch
/repo-context service-taxes                        # Uses default branch
```

**When to Use**

✅ **Use when:**
- Building frontend that calls a backend service
- Implementing service-to-service integration
- Need to understand API contracts before implementation
- Looking for correct import paths for shared types

❌ **Don't use when:**
- Working entirely within a single repository
- Need actual implementation code (clone the repo instead)
- Debugging specific line of code in another repo

**Context Persistence**

After fetching, offer to save for persisted reference:

```
💾 Save context locally to a file?
   → .context/{repo-name}.md (gitignored, session reference)
```

Benefits:
- Avoids repeated API calls during extended integration work
- Enables `@docs/service-investor.md` references in prompts
- Auto-cleaned on next fetch (prevents stale context)

**Reference**

- Context file: `LLM_CONTEXT.md` at root of each <GITHUB_ORG> repository
- <GITHUB_ORG> org: https://github.com/<GITHUB_ORG>
- Generator tool: `npx <PACKAGE_NAMESPACE>/repo-context-generator generate`
