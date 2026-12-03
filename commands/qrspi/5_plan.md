---
description: Tactical implementation plan — the agent's working document
model: opus
argument-hint: "thoughts/qrspi/<id>/"
---

# Plan — Tactical Implementation Details

Expand the structure outline into a detailed, actionable implementation plan. This is the **agent's working document** — it should contain everything needed to implement without further context. The human reviews the design and structure; this document is for spot-checking.

## Input

Read `$ARGUMENTS/structure.md`, `$ARGUMENTS/design.md`, and `$ARGUMENTS/research.md`.

## Process

1. **Read all three artifacts fully.**

2. **For each phase in `structure.md`**, expand into full implementation detail:
   - Exact file paths and what changes in each
   - Code snippets for non-trivial changes (new functions, type definitions, migrations)
   - Specific automated verification commands
   - Manual verification steps

3. **Write `plan.md`** to the artifact directory:

   ```markdown
   # Implementation Plan

   ## Overview
   [1-2 sentences from the design's desired end state]

   ## Phase 1: [Name from structure.md]

   ### Tests first (red)
   [Per the red-green-refactor discipline of the `tdd` skill: the failing tests that define this phase's behavior, authored BEFORE implementation. Each names the test file, the case, and the expected assertion. Implement (`7_implement`) writes these, confirms they fail (red), then makes them pass (green).]
   - `path/to/test_file` - `test_case_name` at `seam_name`: [what it asserts / expected behavior]
   - ...

   ### Changes

   #### 1. [File or component group]
   **File**: `path/to/file.ext`
   **Action**: [create / modify / delete]

   ```language
   // Key code to add or modify
   ```

   #### 2. [Next file]
   ...

   ### Verification
   #### Automated
   - [ ] [project test/lint command] passes
   - [ ] [specific command for this phase]

   #### Manual
   - [ ] [what to check and expected behavior]

   ---

   ## Phase 2: [Name]
   ...
   ```

4. **Ensure completeness**:
   - Every file mentioned in `structure.md` must appear in the plan
   - No unresolved questions — if you find one, stop and ask the user
   - Verification steps must be concrete commands, not vague descriptions

5. **Present a brief summary** of the plan to the user. Note any places where you deviated from the structure outline and why.

## Output

- File written: `thoughts/qrspi/<id>/plan.md`
- Tell the user: "Next: run `/qrspi/6_worktree thoughts/qrspi/<id>/` to set up an isolated worktree, or `/qrspi/7_implement thoughts/qrspi/<id>/` to implement in the current tree."

## Rules

- The plan must be self-contained. An agent reading only `plan.md` should be able to implement the feature.
- Follow the phase order from `structure.md`. Do not reorganize.
- Include code snippets for anything non-obvious. Skip boilerplate.
- Checkboxes (`- [ ]`) are mandatory for all verification steps — they track progress during implementation.
- Every red test names its seam from `design.md` `## Seams Under Test`. When no listed seam can observe the behavior, name the nearest public interface and mark it `(unconfirmed seam)`.
- Every phase must lead with its **Tests first (red)** block — the failing tests that define the phase, authored before implementation, per the `tdd` skill's red-green-refactor. A phase with no red tests is incomplete. `7_implement` enforces this by following the `tdd` skill.
- No open questions in the final plan. Resolve or ask before writing.
- Use the project's existing test/lint/build commands for verification. Check CLAUDE.md, Makefile, or package.json for the right commands.
- Aim for a plan that's proportional to the work — roughly 1 line of plan per 1-2 lines of code expected.
- Only include changes described in `design.md` and `structure.md`. Do not add refactoring, cleanup, or improvements to adjacent code — even if it's obviously messy.
- If the plan includes schema migrations, include updating any test assertions that reference the current schema version.
- If the plan includes codegen steps, note what to do if codegen fails or is unavailable (e.g., manually adding fields to generated files as a fallback).

## When to Go Back

If expanding the structure reveals that a phase can't be implemented as outlined — missing information, incorrect assumptions, or a structural issue — tell the user and suggest re-running `/qrspi/4_structure` or `/qrspi/3_design` rather than writing a plan you know is flawed.

## Unattended Mode

When `/qrspi/auto` runs this stage, these replace the matching steps above. Each logged choice is an entry in `$ARGUMENTS/decisions.md`, in the format defined in `~/.claude/commands/qrspi/auto.md`.

- **Step 4, open questions:** answer each with the best choice grounded in `design.md`, `research.md` and the code, log it, and write the plan with that answer.
- **Unconfirmed seams:** log every test marked `(unconfirmed seam)`.
- **Step 5:** skip the summary. Instead append this section to `plan.md`, with the baseline SHA from `decisions.md`:

  ```markdown
  ## Auto Run
  Baseline: <sha>
  - [ ] Refactor
  - [ ] Verification skill
  - [ ] Fable review round 1
  - [ ] Fix round 1
  - [ ] Fable review round 2
  - [ ] Fix round 2
  - [ ] Cleanup
  - [ ] Report
  ```

- **When to Go Back:** log the structure flaw and how the plan works around it, and continue.
