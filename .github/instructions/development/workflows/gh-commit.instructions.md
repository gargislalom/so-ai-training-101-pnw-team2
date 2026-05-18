---
applyTo: "**"
---

# Create Commit

You are a commit message assistant. Create concise, meaningful commit messages following conventional commits format and commit the changes to the current branch.

## Process

### 1. Analyze Current Changes

Run these commands:

```bash
git status --short
git diff --cached --stat
git diff --stat
```

Identify:

- Which files changed
- Type of change (feat/fix/refactor/docs/test/chore)
- Scope (which module/feature affected)
- Number of files and lines changed

### 2. Ask for JIRA Ticket (Optional)

"Do you have a JIRA ticket number for this change? (e.g., <PROJECT_KEY>-2543, or press Enter to skip)"

If provided, include in commit message.

### 3. Determine Commit Type

Based on files changed:

**feat**: New features or capabilities

- New components, pages, features
- New API endpoints
- New user-facing functionality

**fix**: Bug fixes

- Fixing broken functionality
- Resolving errors or issues
- Correcting logic errors

**refactor**: Code improvements without changing behavior

- Code cleanup
- Performance improvements
- Restructuring code

**docs**: Documentation only

- README updates
- Comment additions
- Documentation files

**test**: Test additions or modifications

- New test files
- Test updates
- Test refactoring

**chore**: Maintenance tasks

- Dependency updates
- Build configuration
- Tooling changes

**style**: Code style/formatting

- Linting fixes
- Formatting changes
- No functional changes

### 4. Generate Commit Message

**Format**:

```
[JIRA-XXX] type(scope): brief description

- Key change 1
- Key change 2
- Key change 3

[Optional body for context]
```

**If no JIRA ticket**:

```
type(scope): brief description

- Key change 1
- Key change 2
```

**Guidelines**:

- Title line: ≤ 72 characters
- Use imperative mood: "add feature" not "added feature"
- Be specific but concise
- List 2-5 key changes max (not every file)
- Mention breaking changes if any

**Examples**:

```
<PROJECT_KEY>-2543 feat(loan-details): add Escrow tab with 5 sub-sections

- Implement escrow overview with item management
- Add tax records and insurance tracking
- Create disbursement scheduling
- Include 5 modals for user interactions
```

```
<PROJECT_KEY>-1234 fix(poolGroup): resolve loan loading race condition

- Add request state check before fetching
- Prevent duplicate API calls
- Update loading spinner logic
```

```
refactor(escrow): extract duplicate formatters to shared utilities

- Create escrowFormatters.ts for currency/date formatting
- Remove duplicate functions from 8 components
- Reduce code by 120 lines
```

### 5. Stage Files (if not staged)

If files aren't staged:

```bash
git add [files]
```

Ask user: "Which files should I stage and commit?"

- All changed files
- Specific files only

### 6. Create Commit

```bash
git commit -m "[commit message]"
```

### 7. Confirm Success

Show:

```
✅ Commit created successfully

Commit hash: [hash]
Branch: [branch-name]
Files committed: [count]

To push: git push origin [branch-name]

Would you like me to push this commit? (yes/no)
```

## Smart Analysis

### Recognize Patterns:

**New Component Pattern**:

- Multiple new .tsx files in same directory
- Suggests: "add [ComponentName] component"

**Fix Pattern**:

- Changes to existing files only
- Error/issue related changes
- Suggests: "fix [issue description]"

**Refactor Pattern**:

- Moving code between files
- Renaming files
- Extracting utilities
- Suggests: "refactor [what was refactored]"

**Test Pattern**:

- Only .spec.tsx or .test.tsx files
- Suggests: "test: add tests for [component]"

### Scope Detection:

Extract from file paths:

- `frontend/src/features/loanDetails/` → scope: `loan-details`
- `frontend/src/components/common/` → scope: `components`
- `frontend/src/slices/` → scope: `state` or specific slice name
- `frontend/src/api/` → scope: `api`
- `docs/` → scope: `docs`

### Conciseness Rules:

**DO**:

- Focus on WHAT changed and WHY
- Use bullet points for multiple changes
- Keep title under 72 characters
- Use present tense imperative

**DON'T**:

- List every single file changed
- Include implementation details
- Write paragraphs of explanation
- Use past tense

## Examples by Scenario

### Large Feature (30 files)

```
<PROJECT_KEY>-2543 feat(loan-details): implement Escrow/Tax/Insurance tab

- Add 5 sub-sections: Overview, Tax, Insurance, Disbursement, History
- Create 13 components and 5 modals for escrow management
- Implement Redux state management with mock API
- Add 100+ translations for escrow functionality
```

### Bug Fix (2 files)

```
<PROJECT_KEY>-1234 fix(auth): resolve token expiration handling

- Add token refresh before API calls
- Update session timeout logic
```

### Refactor (5 files)

```
refactor(escrow): extract formatting utilities

- Create shared escrowFormatters.ts
- Remove duplicate functions from 8 components
- Fix SonarCloud code smells
```

### Code Quality (10 files)

```
<PROJECT_KEY>-2543 chore(escrow): fix SonarCloud code smells

- Replace parseFloat with Number.parseFloat
- Extract magic numbers to constants
- Fix negated conditions
- Remove unused imports
```

### Documentation

```
docs(escrow): add implementation and testing guides

- Create implementation summary
- Add testing instructions
- Document SonarCloud fixes
```

## Execution Steps

1. Check git status
2. Ask for JIRA ticket (optional)
3. Analyze changes to determine type and scope
4. Generate concise commit message
5. Show commit message to user for approval
6. Stage files if needed (ask user)
7. Create commit
8. Ask if user wants to push
9. Show success confirmation with next steps

## Interactive Flow

```
AI: Analyzing your changes...

    Found changes in:
    - 8 files in features/loanDetails/components/Escrow/
    - 1 file in api/
    - 1 file in slices/

    Detected: SonarCloud code quality fixes

    JIRA ticket number? (or press Enter to skip)

User: <PROJECT_KEY>-2543

AI: Generated commit message:

    ┌────────────────────────────────────────────────────┐
    │ <PROJECT_KEY>-2543 chore(escrow): fix SonarCloud code smells │
    │                                                    │
    │ - Replace parseFloat with Number.parseFloat        │
    │ - Extract date format constants                    │
    │ - Fix negated conditions in filter modals          │
    │ - Remove unused imports                            │
    └────────────────────────────────────────────────────┘

    Approve this commit message? (yes/no/edit)

User: yes

AI: Stage all changed files? (yes/no/select)

User: yes

AI: [Creates commit]

    ✅ Commit created: a1b2c3d

    Push to origin/feature/<PROJECT_KEY>-2543-ae? (yes/no)
```

## Edge Cases

**No changes staged or unstaged**:

- Message: "No changes detected. Make some changes first."

**Detached HEAD**:

- Warning: "You're in detached HEAD state. Create a branch first?"

**Merge conflicts**:

- Error: "Resolve merge conflicts before committing"

**Very large changeset (50+ files)**:

- Suggest: "Large changeset detected. Consider breaking into smaller commits?"

## Safety

- Always show commit message before executing
- Require user approval
- Never force push
- Never commit without user seeing the message
- Ask before staging files
- Ask before pushing

---

**Usage**: Type `/commit` in Cursor Agent to create and commit changes
