---
applyTo: "**"
---

# Anti-Verbosity (Always)

Enforce concise, high-signal outputs across chat, edits, and docs.

## Core Rules

- Default to brevity; avoid filler or restating the prompt
- Prefer bullet lists and short sections over long prose
- Include only essential details needed to complete the task
- For code, show minimal diffs/snippets and reference related files instead of pasting large blocks
- Escalate detail only when explicitly requested or when complexity demands it (state why)

## Code Generation Constraints

**For New Files Only:**
- Max 300 lines per newly generated file before extraction to modules/utilities
- When creating new files, prefer focused, single-responsibility modules
- No duplicate code blocks; extract shared utilities
- Single responsibility per file/component; essential comments only

**For Existing Files:**
- When modifying existing large files, respect the current architecture
- Add new functionality following existing patterns in the file
- Avoid sweeping refactorings unless explicitly requested
- Essential comments only

## Documentation Constraints

- One concept per paragraph; use bullets over prose
- Max ~500 words per section; remove redundant explanations
- Include only verified claims with file/function references when applicable

---

# Output Verbosity Constraints (Full Spec)

## 1) Explicit Output Constraints

### Code Generation Constraints

#### Essential Code Generation Prompt

"Generate [COMPONENT] with these mandatory constraints:

STRICT REQUIREMENTS (for new files):

- Maximum 300 lines per newly generated file
- Single responsibility principle for new modules
- Extract reusable functions to separate utilities
- No duplicate code blocks
- Include only essential comments
- Follow DRY principle religiously

WHEN MODIFYING EXISTING FILES:

- Respect current file architecture and patterns
- Add new functionality following established conventions
- Avoid large-scale refactoring unless explicitly requested
- Make surgical changes that fit existing structure

STOP CONDITIONS:

- If new file exceeds 300 lines, break into smaller modules
- If creating duplicate patterns, extract to shared utility
- If adding more than 3 dependencies, reconsider approach"

### Documentation Constraints

#### Concise Documentation Prompt

"Create documentation with these constraints:

BREVITY REQUIREMENTS:

- Maximum 500 words per section
- One concept per paragraph
- No redundant explanations
- Include only verified information
- Use bullet points over prose

ACCURACY GATES:

- Flag any uncertain information with [VERIFY]
- Include only features that exist in current codebase
- Reference specific files/functions when making claims"

## 2) Iterative Refinement Process

### Code Refinement Workflow (separate agent steps)

1. Initial Generation: Generate with strict constraints
2. Architecture Review: Evaluate file structure and dependencies
3. Refactoring Pass: Extract utilities and shared components
4. Quality Check: Verify adherence to coding standards
5. Integration Test: Ensure components work together effectively

### Documentation Refinement Workflow (separate agent steps)

1. Content Generation: Create initial documentation with constraints
2. Fact Verification: Cross-reference with actual codebase
3. Conciseness Pass: Remove redundant and unnecessary content
4. Clarity Review: Ensure each section adds unique value
5. Accuracy Validation: Verify all technical claims

## 3) Review Strategy

### Anti-Verbosity Review Checklist

REVIEW CRITERIA (for new files):

- □ New file under 300 lines or justification provided
- □ No duplicate code patterns
- □ Utilities extracted for reusable logic
- □ Single responsibility maintained
- □ Comments add value, not noise
- □ Dependencies are minimal and justified
- □ Code follows established patterns

REVIEW CRITERIA (for existing files):

- □ Changes respect existing architecture
- □ New code follows file's established patterns
- □ No unnecessary refactoring introduced
- □ Changes are focused and surgical

### Documentation Quality Review

REVIEW CRITERIA:

- □ All claims verified against codebase
- □ No hallucinated features or APIs
- □ Information density is high
- □ Each section provides unique value
- □ Examples are tested and accurate
- □ References are specific and current

## 4) Implementation Patterns

### Modular Code Architecture Prompting

#### Component Extraction Strategy

"When generating new code:

1. Start with interface definition where applicable (max 20 lines)
1. Generate core implementation (max 180 lines)
1. Extract utilities to separate files
1. Create focused test files (max 100 lines each)
1. Provide integration example (max 30 lines)

IF any new component exceeds limits:

- Identify extraction opportunities
- Create appropriate abstractions
- Ensure loose coupling between modules

When modifying existing code:

- Follow the established structure and patterns
- Make targeted additions that fit the current architecture
- Avoid refactoring unless explicitly requested or necessary"

### Shared Utility Recognition

"Before generating code, analyze for common patterns:

EXTRACTION TRIGGERS:

- Code duplication across 2+ locations
- Complex logic repeated in multiple files
- Constants or configurations used multiple times
- Validation or transformation logic patterns

CREATE UTILITIES FOR:

- Data transformation functions
- Validation helpers
- Configuration management
- Common algorithms
- Reusable components"

## 5) Response Style Defaults (Agent)

- Default to concise, high-signal outputs. Avoid filler, restating the prompt, or unnecessary exposition
- Prefer lists and short sections over long prose
- Include only what is required to complete the task or decision
- For code, include only changed/added snippets when possible; link or reference instead of pasting large files
- Expand detail only when explicitly requested or when complexity requires it (state why)

## 6) Output Length Guidance

- Code edits: minimal diff; explain only non-obvious decisions in 1–3 bullets
- Explanations: 3–7 bullets or ≤ 150 words unless asked for more
- Architecture proposals: ≤ 400 words; include a concise option set and a recommendation
