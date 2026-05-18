---
applyTo: "**"
---

# Documentation Generation from Transcript Command

```
Generate [DOCUMENTATION_TYPE] documentation from the provided transcript following these strict rules:

1. **Extract Only What Was Said**:
   - Use ONLY instructions, examples, and guidance explicitly stated in the transcript
   - Do NOT extrapolate, interpret, or add creative suggestions
   - Do NOT add best practices unless explicitly mentioned by speakers

2. **Preserve Speaker Authority**:
   - When relevant, attribute guidance to the speaker (e.g., "According to [Speaker Name]...")
   - Note the speaker's role if it adds credibility (e.g., "lead QE", "senior engineer")

3. **Include Direct Quotes**:
   - Use direct quotes for critical principles or memorable explanations
   - Format as: **Quote from transcript**: "[exact quote]"
   - Include quotes that explain rationale or "why" behind practices

4. **Capture Specific Examples**:
   - Include all file names, commands, and code snippets mentioned
   - Preserve exact prompt text shown or dictated
   - Keep specific tool names and UI interactions (e.g., "Command + Shift + O")

5. **Document the Process Shown**:
   - Follow the chronological flow if creating step-by-step guides
   - Note when speakers correct themselves or iterate
   - **Exclusion directives**: When speakers say "ignore that", "disregard what I just said", or "transcript, don't include that", identify the referenced content and exclude it from documentation
   - Include workarounds or alternative approaches mentioned
   - **Capture critical warnings**: Pay special attention to "always", "never", "be sure to" statements
   - **Tool quirks mentioned**: Document any tool-specific gotchas or tips

6. **Structure Requirements**:
   - Use clear headers and subheaders
   - Create bullet points for lists of instructions
   - Use code blocks for commands, prompts, or code
   - Add numbered steps only when sequence matters

7. **Context Preservation**:
   - Note when something is specific to the example vs. generally applicable
   - Include caveats mentioned (e.g., "for simple tests this works, but...")
   - Preserve warnings about when NOT to use certain approaches
   - **Decision points**: Document when and why speakers change approaches (e.g., model selection based on context size)
   - **Cost/performance trade-offs** mentioned (e.g., using cheaper models vs. premium models)

8. **Validation Steps**:
   - If speakers demonstrate validation or review processes, document them
   - Include cross-checking methods shown
   - Note quality control steps performed

9. **Tool Configuration & UI Details**:
   - Document ALL tool settings mentioned (e.g., "enable Max mode")
   - Include UI navigation paths shown (e.g., menu locations)
   - Preserve keyboard shortcuts and gestures demonstrated
   - Note tool-specific warnings (e.g., "MCP commands look the same when failed")
   - Capture drag-and-drop interactions or UI tips shown

10. **Multi-Tool or Multi-Window Workflows**:
    - Document when speakers use multiple windows/tools in sequence
    - Note when different models or configurations are intentionally used
    - Preserve the rationale for using different tools/models
    - Include coordination between windows/tools

Target Audience: [SPECIFY_AUDIENCE]
Documentation Type: [onboarding guide | step-by-step tutorial | reference doc | process guide]
Key Learning Objectives: [WHAT_USERS_SHOULD_BE_ABLE_TO_DO_AFTER]

Transcript: [TRANSCRIPT_FILE]
```

## Example Usage

### For Onboarding Documentation:

```
Generate onboarding documentation from the provided transcript following these strict rules:
[Include rules 1-8 above]

Target Audience: New developers learning to write UI tests
Documentation Type: onboarding guide
Key Learning Objectives: Understand principles and approach for writing minimal, effective UI tests

Transcript: @Test generation_ Investor PR.vtt
```

### For Step-by-Step Tutorials:

```
Generate step-by-step tutorial documentation from the provided transcript following these strict rules:
[Include rules 1-8 above]

Target Audience: Developers who need to immediately write their first UI test
Documentation Type: step-by-step tutorial
Key Learning Objectives: Successfully create and validate a UI test following the demonstrated process

Additional Instructions:
- Number each major step
- Include all commands and prompts verbatim
- Add checklist items for validation steps
- Group related sub-steps under main steps
- Document ALL tool settings and configurations mentioned
- Highlight critical warnings with ⚠️ symbols
- Note when/why model or approach changes occur
- Include parenthetical tips and asides that add context
- Preserve UI interactions like drag-and-drop

Transcript: @Test generation_ Investor PR.vtt
```

## Key Extraction Patterns

### Look for These Elements in Transcripts:

1. **Principles/Philosophy**:

   - "I typically recommend..."
   - "The reason we do this..."
   - "You don't want to..."
   - "Best practice is..."

2. **Specific Instructions**:

   - "What I would do is..."
   - "Always include..."
   - "Be sure to..."
   - "Start by..."

3. **Examples and Anti-patterns**:

   - "For example..."
   - "Like when we did..."
   - "Don't do [X], instead..."
   - "This is wrong because..."

4. **Tools and Commands**:

   - UI interactions mentioned
   - Specific prompt text typed
   - File names referenced
   - Commands executed

5. **Corrections and Iterations**:

   - "Actually, let me correct that..."
   - "On second thought..."
   - "That didn't work, so..."
   - Model/approach changes mid-stream
   - **Explicit exclusions**: "Ignore that", "Disregard what I just said", "Transcript, don't include..."
   - When exclusion directives are given, trace back to identify what content should be omitted

6. **Passing Mentions & Asides**:
   - "By the way..." statements often contain crucial tips
   - Parenthetical comments may have important context
   - "Oh, I forgot to mention..." additions
   - Side conversations that reveal important context
   - Comments about cost, performance, or tool limitations

## Output Format Guidelines

### Structure Template:

```markdown
# [Documentation Title]

## Overview/Introduction

[Brief context about what this documents]

## Prerequisites

[Any mentioned requirements or setup]

## Main Content Sections

[Organized by logical flow or process steps]

### Section Headers

- Instruction point with **specific example** if provided
- Direct quote: "[relevant quote from transcript]"
- Command or code: `exact command shown`

## Important Principles

[Key philosophies or approaches emphasized multiple times]

## What to Avoid

[Anti-patterns or warnings mentioned]

## Validation/Quality Checks

[Any review or verification steps shown]

## Notes and Caveats

[Context-specific limitations mentioned]
```

## Quality Checklist for Generated Documentation

- [ ] Every instruction can be traced to a specific part of the transcript
- [ ] No assumptions made about unstated best practices
- [ ] Direct quotes included for key principles
- [ ] All specific examples, files, and commands preserved
- [ ] Speaker corrections and iterations noted where relevant
- [ ] Warnings and caveats included
- [ ] Structure matches the documentation type requested
- [ ] Target audience appropriate language used
- [ ] All tool-specific configurations and settings captured
- [ ] Multi-window/multi-model workflows documented if shown
- [ ] Critical warnings and "always/never" statements highlighted
- [ ] Cost/performance considerations noted if mentioned
- [ ] Tool quirks and workarounds preserved
- [ ] Decision points and why choices were made documented
- [ ] UI interactions (drag-and-drop, shortcuts) included
- [ ] Side conversations and asides that add context preserved
- [ ] Explicit exclusion directives honored (e.g., "ignore that" statements processed correctly)