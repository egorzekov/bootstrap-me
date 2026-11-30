# Plan template

Copy this structure into `tmp/<dd-mm-yyyy>-<task-name>.md` and fill every section. Delete a section only if it is truly not applicable, and say why in one line. Replace every `<...>`; no placeholder may remain.

Remember the calibration: the implementer is a competent agent working cold. Write down every decision it cannot guess in concrete code blocks where possible (types, fields, signatures, exact data, formulas, state transitions, control flow, semantics, invariants, repo rules). Include complete or near-complete bodies for small pure functions and core algorithms when they are the design. Do not transcribe what the implementer already knows how to derive (test implementations, imports, repetitive boilerplate, step-by-step coding loop).

````markdown
# <Task name> Implementation Plan

> **For the implementer:** You are a competent agent working cold on this repo. Execute the tasks in order, each ending in its commit. Commit messages contain only the planned message; never add AI or tool attribution (`Generated with`, `Co-Authored-By`, assistant/model credits, or similar trailers). This plan specifies what to build, the exact semantics and data, what behaviors to test and how to verify — you decide the mechanical how, following the repo conventions named below. If the plan does not match reality or leaves a real decision open, stop and ask; do not guess.

**Date:** <dd-mm-yyyy>
**Goal:** <one sentence: what exists when this is done>
**Architecture:** <2-4 sentences: the approach and why>
**Tech stack:** <languages, frameworks, libraries, versions that matter>

## 1. Affected files

| Action | Path | Responsibility |
|--------|------|----------------|
| Create | `exact/path/new_module.rs` | <one responsibility> |
| Modify | `exact/path/existing.rs` | <what changes and why> |
| Modify | `exact/path/__tests__/existing.test.rs` | <what it covers> |
| Delete | `exact/path/old.rs` | <why it goes> |

Do not touch: <files or areas out of bounds>

## 2. Context

- **Why:** <the problem and the user-visible outcome>
- **Existing code to read first:** `path/a.rs` (<what to learn from it>), `path/b.rs`
- **Patterns to follow:** <naming, error handling, module layout, each with a file to imitate>
- **Project rules that apply:** <rules copied from AGENTS.md/CLAUDE.md — the implementer may not read them>

### Assumptions
- <decision taken in place of asking, and why>

### Non-goals
- <what this plan deliberately does not do>

## 3. Pre-flight

Run from `<directory>`. Do not start if the baseline is red; report it instead.

```bash
<test/verification command>    # expected: <result>
```

## 4. Core design

The types, fields, signatures, exact data, algorithms and invariants the implementer cannot guess, in the real language. Later tasks must use these names exactly. Prefer concrete code blocks over prose. Include complete or near-complete bodies for small pure functions and core state transitions; omit imports, tests, and obvious repetitive glue rather than omitting the design-bearing logic.

```<lang>
// path/to/module.ext
<real signatures, enum variants, exact data tables, non-obvious logic>
```

<Short notes on data flow, error cases, and invariants.>

## 5. Tasks

### Task 1: <component or behavior>

**Files:**
- Create: `exact/path/file.ext`
- Modify: `exact/path/existing.ext`
- Test: `exact/path/__tests__/file.test.ext`

**What to build:** <precise behavior: semantics, edge cases, rejection paths — a few sentences or bullets>

**Key design:** <only when non-obvious — signatures, enum variants, exact data, formulas, state transitions, and core control flow; omit this block when "What to build" already covers it>

```<lang>
<concrete signatures / exact data / core algorithm bodies; no test implementations>
```

**Tests required:** <one line per behavior: the observable outcome or rejection path to cover, per the repo's test rules — no test code>

**Verify:**

Run: `<exact command>` — expected: `<result>`

**Commit:** `<type>: <message>`

### Task 2: <next coherent change>

<same structure>

## 6. Risks and rollback

| Risk | Likelihood | Mitigation or check |
|------|------------|---------------------|
| <risk> | low/med/high | <how to avoid or detect> |

Rollback: <how to undo, e.g. `git revert <range>`>

## 7. Acceptance criteria

- [ ] <observable, testable criterion mapped to a requirement>
- [ ] <...>

## 8. Final verification

```bash
<full test/verification command>   # expected: <...>
```

## 9. Report back

When finished, report: outcome (done / partial / blocked), each verification command with its result, the list of files changed, deviations from this plan with the reason, and open questions.

## 10. Open questions

- <anything still unresolved; if none, write "None">
````

## Notes for the author

- Task size: 15-30 minutes of work, one coherent change, one commit. Order tasks so dependencies come first and the repo stays green after each one.
- The "Key design" block is for what the implementer cannot guess: exact ids, quantities, compositions, command semantics, validation rules, formulas, state transitions, non-obvious invariants. Prefer code blocks over prose whenever the decision has a real code shape; use prose only when it is genuinely clearer.
- Never write test implementations, never write "write a failing test and watch it fail" steps, never transcribe imports or repetitive boilerplate. Do write the design-bearing production logic itself when it is small enough to pin down exactly. Name the existing file to imitate when a pattern matters.
- Commit messages follow the repo's convention. Check `git log --oneline -10`.
- Commit messages contain only the planned message. Never add AI or tool attribution: no `Generated with`, `Co-Authored-By`, assistant/model credits, or similar trailers.
- Exact commands with expected output for every verification; vague "run the tests" is a plan defect.
