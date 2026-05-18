---
applyTo: "**"
---

# Address PR Comments

Professional workflow for addressing GitHub PR comments with proper categorization and responses.

## Purpose

Systematically review unresolved PR comments, categorize by resolution type, and draft professional responses using GitHub CLI and GraphQL API.

## Prerequisites

- GitHub CLI (`gh`) installed and authenticated
- Write access to the PR
- Repository name and PR number

## Process Overview

1. **Get Repository and PR** - Ask for repo name and PR number
2. **Fetch Unresolved Comments** - Get all unresolved review threads
3. **Categorize Comments** - Sort by resolution type
4. **Make Local Fixes** - Address Category 1 comments with code/doc changes
5. **Draft Responses** - Generate professional, concise replies for all comments
6. **⚠️ CHECKPOINT 1: Review & Approve** - Present all fixes and responses for approval
7. **Commit & Push** - User commits and pushes changes
8. **⚠️ CHECKPOINT 2: Confirm Post** - Get final approval to post responses
9. **Post Responses** - Add approved replies to GitHub comments

**CRITICAL**: Human approval required at two checkpoints before any public actions.

---

## Step 1: Get Repository and PR Details

Repository owner is always `<GITHUB_ORG>`. Ask user for repository name, PR number, and first name:

```
What is the repository name?

What is the PR number you want to address comments for?

What is your first name? (Used to prefix AI-generated comments, e.g. [AI Kevin])
```

Store as:

- `$REPO_OWNER = "<GITHUB_ORG>"`
- `$REPO_NAME` (from user)
- `$PR_NUMBER` (from user)
- `$USER_FIRST_NAME` (from user)

---

## Step 2: Fetch Unresolved Comments

Run GitHub CLI command:

```bash
gh api graphql -f query='
query {
  repository(owner: "$REPO_OWNER", name: "$REPO_NAME") {
    pullRequest(number: $PR_NUMBER) {
      reviewThreads(first: 50) {
        nodes {
          id
          isResolved
          comments(first: 10) {
            nodes {
              id
              databaseId
              body
              author {
                login
              }
              path
              line
              createdAt
            }
          }
        }
      }
    }
  }
}' --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved == false) | {isResolved: .isResolved, threadId: .id, comments: [.comments.nodes[] | {id: .databaseId, body: .body, author: .author.login, path: .path, line: .line, createdAt: .createdAt}]}'
```

---

## Step 3: Categorize Comments

For each unresolved comment, categorize by type:

### Category 1: Makes Sense - Needs Code/Doc Fix

**Indicators:**

- Bug found
- Missing functionality
- Incorrect implementation
- Documentation error

**Action**: Fix code/docs, then respond with confirmation

### Category 2: Makes Sense - Needs Clarification

**Indicators:**

- Question about design decision
- Asking about existing pattern
- Request for explanation
- Backwards compatibility concern

**Action**: Provide professional explanation

### Category 3: Future Discussion

**Indicators:**

- Architectural debate
- Team process question
- Long-term strategy
- Requires team decision

**Action**: Acknowledge and flag for team discussion

### Category 4: Does Not Apply

**Indicators:**

- Already addressed
- Misunderstanding of code
- Not relevant to changes

**Action**: Politely clarify

---

## Step 4: Make Local Fixes

For each Category 1 comment (Needs Code/Doc Fix), make the necessary changes locally.

### Process:

1. **Identify fix location** - Determine which file(s) need changes
2. **Make changes** - Use appropriate tools to fix the issue
3. **Track changes** - Keep list of all files modified for later presentation
4. **Verify changes** - Check for syntax errors and linter issues

### What Gets Fixed:

- **Bug fixes** - Null checks, error handling, logic errors
- **Missing functionality** - Add requested features/methods
- **Incorrect implementation** - Fix wrong patterns or approaches
- **Documentation errors** - Update README, comments, JSDoc, etc.

### What Does NOT Get Fixed (Ask User First):

- **Architectural changes** - Require team discussion
- **Ambiguous requests** - Stop and ask for clarification
- **Large refactors (>50 lines)** - Require explicit approval
- **Uncertain fixes** - Stop and confirm with user

### Important Notes:

- Make ALL Category 1 fixes before drafting responses
- User will see the diffs in their IDE before committing
- Changes are local only until user commits and pushes
- Track all modified files to include in response text

---

## Step 3.5: Confirm When Uncertain ⚠️

**CRITICAL RULE**: If uncertain about any comment, STOP and ASK USER for confirmation.

### When to Ask for Confirmation

**ALWAYS confirm when:**

- Comment is ambiguous or unclear
- Multiple valid interpretations exist
- Action would delete significant code (>20 lines)
- Action would change architecture or patterns
- You're not 100% certain of the intent
- Comment involves team process decisions

### Confirmation Template

```
⚠️ UNCERTAIN - Need confirmation:

**Comment**: "[exact comment text]"
**File**: [file:line]
**My interpretation**: [what you think it means]
**Uncertainty**: [specific concerns]

Should I proceed with this approach?
```

### Example Scenarios

**Ambiguous Comment**: "Should we remove this?" → Ask user to clarify intent
**Team Decision**: "Do we want to commit these docs?" → Confirm team decision before responding

### When NOT to Confirm

Proceed without confirmation when:

- Comment is crystal clear ("Fix typo in line 10")
- Action is obvious and low-risk ("Remove unused import")
- You have complete context and certainty

---

## Step 5: Draft Responses

For each comment, draft a professional response based on category and action taken. **Do NOT post yet** - these will be reviewed at CHECKPOINT 1. The comments should be clear that they are originating from an AI model instead of a human, so prefix any comments published with `[AI $USER_FIRST_NAME]` (e.g. `[AI Kevin]`).

### Response Templates

**For Category 1 (Code/Doc Fixes):**

```
[AI Bob] ✅ Fixed. [Brief explanation of change made - typically one sentence, but use more only if necessary. Be clear and concise]

Files changed:
- [file1.ts] - [brief description]
- [file2.md] - [brief description]
```

**For Category 2 (Clarifications):**

```
[AI Daphne] [2-3 sentence professional explanation addressing the concern]
```

**For Category 3 (Future Discussion):**

```
[AI Charlie] Flagged for team discussion. [Current approach context in 1-2 sentences]
```

**For Category 4 (Does Not Apply):**

```
[AI Edgar] [Brief clarification of why comment doesn't apply]
```

### Response Guidelines

**Quality Standards:**

- Keep responses 1-3 sentences maximum (be direct and factual)
- Use professional tone (friendly but not casual, acknowledge valid concerns)
- Include file changes for Category 1 fixes
- Reference specific files/lines if helpful
- Don't guess or assume - verify claims before posting
- Store ALL drafted responses for review

**Don't:**

- Post responses yet (wait for CHECKPOINT 1)
- Be defensive or dismissive
- Over-explain simple fixes
- Use emojis excessively (one ✅ is fine)
- Write paragraphs

### Important:

- Draft ALL responses before moving to CHECKPOINT 1
- Track which response goes with which comment
- Include list of modified files for Category 1 responses

---

## Step 6: ⚠️ CHECKPOINT 1 - Review & Approve

**CRITICAL**: Present ALL changes and drafted responses to user for approval before proceeding.

### Presentation Format:

Show each comment with its original text, action taken, files modified, and drafted response. See Example Workflow section for detailed format.

### User Decision Points:

**If user types "approve" (or otherwise clearly indicates approval):**

- Mark checkpoint as passed
- Proceed to Step 7 (Commit & Push)

**If user types "modify [comment #]":**

- Ask what should be changed for that specific comment
- Make adjustments to fix or response
- Re-present the modified plan
- Ask for approval again

**If user types "cancel":**

- Stop workflow immediately
- Preserve all local changes for manual handling
- Note: User can still manually commit and post responses later

---

## Step 7: Commit & Push Changes

After user approval at CHECKPOINT 1, offer to commit and push the changes.

### Ask User for Preference:

```markdown
✅ Plan approved! Ready to commit and push your changes.

**Files Modified**:

- [list all modified files]

**Suggested Commit Message**:
```

fix: address PR review comments

- [Brief description of fix 1]
- [Brief description of fix 2]
  [etc.]

Addresses comments in PR #[number]

```

**Would you like me to commit and push these changes for you?**

Type:
- `yes` - I'll commit and push for you
- `no` - You'll commit and push manually
```

### If User Types "yes":

Execute the following commands:

```bash
# Stage all modified files
git add [list of files]

# Commit with generated message
git commit -m "fix: address PR review comments

- [Brief description of fix 1]
- [Brief description of fix 2]

Addresses comments in PR #[number]"

# Push to remote
git push
```

Then confirm: "✅ Changes committed and pushed successfully!"

### If User Types "no":

Provide manual instructions:

````markdown
**Commands to Run**:

```bash
# Review your changes
git status
git diff

# Stage all changes
git add [files]

# Commit with message
git commit -m "fix: address PR review comments"

# Push to remote
git push
```
````

**Type one of the following**:

- `pushed` - Continue to CHECKPOINT 2
- `cancel` - Stop workflow

````

### Wait for Completion:

- If AI pushed: Proceed directly to Step 8
- If user is pushing manually: **Pause execution** until user types "pushed" or "cancel"
- Do NOT proceed to posting responses until changes are pushed
- If user types "cancel": Stop workflow.
- If user encounters issues, help troubleshoot before continuing

### Why This Matters:

- Responses will reference the fixes
- Reviewers need to see the fixes to verify them
- Prevents posting responses before code is available
- Maintains logical workflow order

---

## Step 8: ⚠️ CHECKPOINT 2 - Confirm Post

Final confirmation before posting responses to GitHub.

### Final Check:

```markdown
✅ Changes have been pushed to remote!

**Ready to post responses to GitHub?**

This will post [X] comments to PR #[number]:
- [X] Code fix confirmations
- [X] Clarifications
- [X] Future discussion flags
- [X] Does not apply clarifications

**⚠️ Responses are permanent once posted.**

**Type one of the following**:
- `post` - Post all responses to GitHub now
- `cancel` - Stop here (you can post responses manually later)
````

### User Decision:

**If user types "post":**

- Proceed to Step 9 (Post Responses)
- Post all drafted and approved responses

**If user types "cancel":**

- Stop workflow
- All changes are committed and pushed
- User can manually post responses later if desired
- Provide summary of what was done

---

## Step 9: Post Responses (Final Step)

For each comment, post reply using GitHub CLI:

```bash
gh api repos/$REPO_OWNER/$REPO_NAME/pulls/$PR_NUMBER/comments \
  -f body="$RESPONSE_TEXT" \
  -F in_reply_to=$COMMENT_ID
```

Where:

- `$REPO_OWNER` = Repository owner
- `$REPO_NAME` = Repository name
- `$PR_NUMBER` = The pull request number
- `$COMMENT_ID` = The `databaseId` from fetched comments
- `$RESPONSE_TEXT` = Your drafted response

**Note**: The `-F` flag is used for integer parameters like `in_reply_to`, while `-f` is used for string parameters like `body`.

---

## Why Conversations Are Not Auto-Resolved

**Human-in-the-Loop Requirement**: Conversations require manual resolution by the reviewer because:

- Auto-resolution assumes fixes are correct
- Reviewer should verify the addressed comment meets their intent
- Maintains quality control and accountability
- Prevents premature closure of important discussions

**Next Steps After Running This Command**:

1. ✅ All responses have been posted
2. 📝 Push any code fixes made
3. 🔄 Request re-review from PR reviewers
4. 👤 Reviewer manually resolves conversations after verification

---

## Example Workflow

```bash
# Steps 1-3: Setup and Analysis
AI: What is the repository name?
User: portal-loan-servicing
AI: What is the PR number?
User: 591
AI: What is your first name?
User: Kevin

AI: Found 6 unresolved comments. Analyzing...
- 3 comments: Code fixes needed
- 2 comments: Clarifications
- 1 comment: Future discussion

# Step 4-5: Fix and Draft
AI: Making local fixes...
✅ Fixed null check in validateUser.ts
✅ Updated README with configuration
✅ Added error handling in processLoan.ts

# Step 6: CHECKPOINT 1 - Present Plan
AI:
## 📋 PR Comment Resolution Plan

**Repository**: <GITHUB_ORG>/portal-loan-servicing
**PR #**: 591
**Total Comments**: 6

### Comment #1: Null check missing
**File**: `src/services/validateUser.ts:45`
**Author**: @willclark-snsc
**Category**: Category 1 - Code Fix

**Original Comment**:
> This will cause a null pointer exception if user is undefined

**Action Taken**: ✅ Fixed in `validateUser.ts` - Added null check

**Drafted Response**:
```

[AI Kevin] ✅ Fixed. Added null check before accessing user.email.

Files changed:

- src/services/validateUser.ts - Added null guard

```

[... 5 more comments similarly formatted ...]

### 📝 Summary
- 1 file modified: team-commands/gh-address-comments.md
- Responses: 3 fixes, 2 clarifications, 1 future discussion

### ✅ APPROVAL REQUIRED
Type: approve, modify [#], or cancel

User: approve

# Step 7: Commit & Push
AI: ✅ Would you like me to commit and push these changes?
Type: yes or no

User: yes

AI: [Executes git add, commit, push]
✅ Changes committed and pushed successfully!

# Step 8: CHECKPOINT 2
AI: Ready to post 6 responses to PR #591?
Type: post or cancel

User: post

# Step 9: Post Responses
AI: ✅ Posted 6 responses

## Summary
**Repository**: <GITHUB_ORG>/portal-loan-servicing
**PR #**: 591
**Responses Posted**: 6
- Code/Doc Fixes: 3 ✅
- Clarifications: 2 ✅
- Future Discussion: 1 🔖

**Next Steps**: Request re-review from PR reviewers
```

---

## Comment Analysis Checklist

## Troubleshooting

### Issue: Command not found - gh

**Error**: `zsh: command not found: gh` or similar

**Solution**:

GitHub CLI is not installed. Install it:

```bash
# macOS
brew install gh

# Or download from https://cli.github.com/

# After installation, authenticate:
gh auth login
```

### Issue: Can't fetch comments

**Check:**

- GitHub CLI authenticated: `gh auth status`
- PR number correct
- Repository access permissions

### Issue: Previous workflow resolved threads

**Note:**

- This workflow no longer auto-resolves threads
- Conversations must be manually resolved by reviewers after verification
- This ensures human oversight of all fixes

### Issue: Response not posting

**Check:**

- Comment ID is `databaseId` not GraphQL `id`
- Response text properly escaped
- API rate limits not exceeded

---

## Integration with Existing Commands

## Integration with Existing Commands

**Related Commands:**

- `/fix-code-smells-typescript` - Address code quality issues before review
- `/gh-commit` - Commit fixes for comment resolutions
- `/gh-push` - Push changes after resolution
- `/gh-create-pr` - Create PR with changes

**Typical Flow:**

1. Run `/fix-code-smells-typescript` to address quality issues
2. Commit and push changes
3. Run `/gh-address-comments` to address review feedback
4. Request re-review
5. Reviewers manually resolve conversations after verification

---

## Notes

- Responses are permanent - review before posting
- Threads remain open until manually resolved by reviewers
- This ensures human verification of all fixes
- Keep tone professional and collaborative
- Focus on clarity over being right

---

**Last Updated**: 2025-11-20
**Command Type**: GitHub Integration
**Use Case**: PR Review Workflow
