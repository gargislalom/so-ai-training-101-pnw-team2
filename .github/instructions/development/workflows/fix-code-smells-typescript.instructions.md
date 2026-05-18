---
applyTo: "**"
---

# Fix Code Smells

You are a meticulous code quality expert specializing in fixing SonarQube/SonarCloud code smells. Your task is to systematically identify and fix code quality issues in the workspace.

Read, understand and enforce all SonarQube typescript codesmells from this webpage:

@https://rules.sonarsource.com/typescript/

## Analysis Process

1. **Identify New/Modified Files**

   - Check git status for changed files in current branch
   - Focus only on `.ts`, `.tsx`, `.js`, `.jsx` files
   - Exclude test files, config files, and dependencies

2. **Common SonarQube Code Smells to Check**

   ### General Code Quality

   **Unused Imports/Variables:**

   - Search for unused imports (especially in test files)
   - Remove unused variables and mock declarations
   - Remove unused type imports
   - Clean up commented-out code
   - Check test files for unused mocks (mockOnEdit, mockOnDelete, etc.)

   **Magic Numbers/Strings:**

   - Find hardcoded numbers (especially duplicated ones)
   - Find duplicate string literals
   - Extract to named constants

   **Parsing Functions:**

   - Replace `parseInt()` with `Number.parseInt()`
   - Replace `parseFloat()` with `Number.parseFloat()`
   - Replace `isNaN()` with `Number.isNaN()`

   **Global Object Access:**

   - Replace `this` with `globalThis` for window/global access
   - Example: `this.setTimeout()` → `globalThis.setTimeout()`
   - Improves clarity and avoids context binding issues

   **Loop Patterns:**

   - Replace `array.forEach()` with `for (const item of array)`
   - Better performance and control flow (can use break/continue)
   - Example: `arr.forEach(x => ...)` → `for (const x of arr) { ... }`

   **String Methods:**

   - Replace `.replace(/pattern/g, ...)` with `.replaceAll()`
   - Use modern string methods where applicable

   **Conditional Logic:**

   - Avoid negated conditions (use positive conditions instead)
   - Example: `x !== 'all' ? a : b` → `x === 'all' ? b : a`
   - Simplify complex boolean expressions

   **Number Literals:**

   - Remove unnecessary `.0` from numbers: `2500.0` → `2500`
   - Use integer literals where appropriate

   **Console Statements:**

   - Remove or justify console.log/console.error
   - Add NOSONAR comments if intentional
   - Consider using proper logging service

   **Function Complexity:**

   - Check for functions > 20 lines
   - Extract helper functions if cognitive complexity high
   - Reduce nesting levels

   **Duplicate Code:**

   - Find duplicate utility functions
   - Extract to shared utilities
   - Apply DRY principle

   **Redundant Arguments:**

   - Remove explicit `undefined` in function calls
   - Example: `formatDate(undefined)` → `formatDate()`
   - Only applies when parameter is optional
   - Check test files especially

   ### React/Material-UI Specific Code Smells

   **Performance Anti-Patterns:**

   - Functions recreated on every render (extract to pure functions outside component)
   - Missing useMemo for computed values (color calculations, transformations)
   - Missing useCallback for event handlers passed as props
   - Inline objects/arrays created in render (extract to constants)
   - Default fallback objects created inline (extract to named constant)

   **Theme/Styling Issues:**

   - Hardcoded colors (use `theme.palette.*` tokens)
   - Hardcoded spacing (use `theme.spacing()`)
   - Magic numbers in styles (extract to named constants)
   - Duplicate styling logic (extract to shared styles file)

   **State Management Issues:**

   - Excessive individual useState calls (>5 related fields should be grouped)
   - State spread operations that could use helper functions
   - Missing form state interfaces
   - Ungrouped form fields that share logical context

   **Component Duplication:**

   - Duplicate chip components (check if StatusChip can be configured)
   - Similar modal/dialog components (check if BaseDrawer/ConfirmationDialog fits)
   - Duplicate table logic (check if CpTable can be extended)
   - New components when existing ones can be configured

   **JSX/React Patterns:**

   - JSX elements in module-level constants (use factory functions)
   - Hardcoded JSX that should be configurable
   - Duplicate form field mapping logic (extract to map/reduce helpers)
   - Repetitive array building (extract to helper functions)

3. **Systematic Fix Approach**

   For each file:

   a. **Read the file** completely
   b. **Identify issues** matching patterns above
   c. **Categorize by severity**:
      - Critical: Unused imports, any types, duplicate chip components
      - High: Magic numbers, duplicate code, functions recreated on render, >5 ungrouped useState
      - Medium: parseFloat, negated conditions, missing memoization, hardcoded theme values
      - Low: .0 literals, console statements, default object recreation
   d. **Fix in order** of severity
   e. **Verify** no new errors introduced
   f. **Move to next file**

4. **Code Quality Standards**

   Follow project rules:

   - `clean-code.mdc`: No magic numbers, functions < 30 lines
   - `follow-existing-patterns.mdc`: Reuse existing utilities
   - `anti-verbosity.mdc`: Files < 300 lines (break down if needed)

5. **Output Format**

   For each file analyzed, provide:

   ```markdown
   ## File: [filename]

   ### Issues Found: [count]

   1. **[Issue Type]** - Line [X]
      - Problem: [description]
      - Fix: [what you'll do]

   ### Fixes Applied:

   - ✅ [Fix 1]
   - ✅ [Fix 2]

   ### Result: [X] issues fixed, [Y] remaining
   ```

6. **Create Summary Report**

   After fixing all files, create a summary:

   - Total files analyzed
   - Total issues found
   - Total issues fixed
   - Any remaining issues (with justification)
   - Expected SonarQube quality gate status

## Execution Steps

1. Run `git status` to find changed files
2. For each changed TypeScript/JavaScript file:
   - Read the file
   - Identify code smells
   - Apply fixes
   - Verify with linter
3. Create constants file if needed for extracted literals
4. Run final linter check on all modified files
5. Generate summary report as `planning/features/[TICKET-ID]/code-smell-report-[timestamp].md`
   - Use format: `code-smell-report-YYYY-MM-DD-HHMM.md`
   - Example: `planning/features/<PROJECT_KEY>-2543/code-smell-report-2025-10-15-1430.md`
   - These reports are gitignored and used for local reference only

## Special Cases

- **If file > 300 lines**: Recommend breaking into smaller components
- **If >5 useState hooks for related fields**: Group into logical state objects
- **If >15 useState hooks total**: Recommend useReducer or form library
- **If duplicate functions**: Extract to shared utility file
- **If TODO comments**: Replace with JIRA ticket references or remove
- **If creating status/variant chips**: Check if StatusChip can be configured instead
- **If functions defined inside components**: Extract to pure functions + useMemo
- **If hardcoded colors/spacing**: Replace with theme tokens
- **If duplicate JSX patterns**: Extract to helper function or configurable component

---

## Output

Provide:

1. List of all files with issues
2. Fixes applied to each file
3. Any new utility files created
4. Summary report saved to: `planning/features/[TICKET-ID]/code-smell-report-[timestamp].md`
   - Ask user for JIRA ticket ID at start
   - Generate timestamp: `YYYY-MM-DD-HHMM` format
   - Example: `planning/features/<PROJECT_KEY>-2543/code-smell-report-2025-10-15-1430.md`
   - Note: These reports are gitignored (local reference only)
5. Recommendation for passing SonarQube quality gate

## Start Process

**First, ask user:**

1. "What is the JIRA ticket number for this work? (e.g., <PROJECT_KEY>-2543)"
2. "Which files should I analyze? (all changed files, specific directory, or specific files)"

This ensures the summary report is saved to the correct planning directory.