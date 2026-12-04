---
name: create-orca-plan
description: Write a self-contained implementation plan to ./tmp/dd-mm-yyyy-task-name.md — exact decisions, concrete code-level design, data and verification for a competent agent working cold, without line-by-line scripting — then ask which configured Orca worker agent should implement it, spawn that worker through the `orca orchestration` API, and follow the repo's `.orca/orca-plan-followup.md` contract. Use when the user says "create-orca-plan", "plan this and hand it to an agent", or wants a plan another agent can implement without further context.
---

# Create Orca plan

Three phases: (1) write a plan that anyone can execute cold, (2) ask who implements it, then spawn that worker with Orca orchestration, (3) follow the repo-specific post-implementation follow-up contract. Do not implement the plan yourself.

This skill works from any agent (Claude, Cursor, OMP, Kimi, Devin, ...). Where it says "ask the user", use your harness's question tool if it has one, otherwise ask in chat and wait for the answer.

## Phase 1: write the plan

### 1. Understand before writing

- Restate the goal in one or two sentences. If the request is ambiguous in a way that changes the design, ask the user (one question at a time) before writing. Otherwise pick the conventional default and record it under Assumptions.
- Explore the codebase instead of asking about things the code can answer: entry points, existing patterns, test framework and commands, lint/type-check commands, naming and file layout conventions, nearby code to imitate.
- Read `AGENTS.md`/`CLAUDE.md` and respect their rules. Copy the rules that matter for this task into the plan, because the implementer may not read them.

### 2. Create the file

```bash
date +%d-%m-%Y          # e.g. 25-11-2026
mkdir -p tmp
```

Path: `<repo-root>/tmp/<dd-mm-yyyy>-<task-name>.md`. The task name is lowercase kebab-case, 2-5 words (`tmp/25-11-2026-add-retry-to-uploader.md`). If the file exists, add `-2`; never overwrite.

Run `git check-ignore -q tmp || echo "tmp/ is not ignored"`. If it is not ignored, tell the user and do not commit the plan.

Write the plan with your file tool, following [plan-template.md](plan-template.md) exactly. Use absolute paths when you later reference the plan file; the implementer may run in a different worktree.

### 3. Plan quality bar

The plan is a contract for a competent agent working cold: it knows how to code, structure tests and run a red-green loop — what it lacks is project context. The plan supplies the context, the decisions, and the important implementation shape. It is not a line-by-line script, but it must be concrete enough that the implementer is not inventing the design from prose. Apply these rules:

- **Start with affected files.** One indexed tree per monorepo package or crate (`# <index> <Action>` on each file leaf, actions `Add`/`Edit`/`Delete`/`Rename`), plus a table keyed by the same index with full path, action and change description, before any task. Table text is uncapped: put conditions and per-file decisions there. Follow the format in [plan-template.md](plan-template.md).
- **Bite-sized tasks.** Each task is one coherent change an implementer finishes in about 15-30 minutes and ends with a commit. Use steps only where ordering matters (e.g. refactor before extending); do not choreograph the implementer's inner loop.
- **Exact paths, exact commands, expected output.** Every verification step names the command and what success looks like.
- **Design in real code, not just prose.** Use markdown code blocks for the important implementation shape: type and enum definitions, struct fields, function/method signatures, constants, exact data, and the control flow of non-obvious algorithms. For small pure functions and core state transitions, include complete or near-complete bodies when they are the design. The implementer should be able to reconstruct the module without inventing names, formulas, branches, or data. Do NOT transcribe imports, test bodies, repetitive mechanical glue, or boilerplate the implementer can obviously derive — name the existing file to imitate instead.
- **Tests as requirements, not as scripts.** Specify which behaviors and rejection paths must be covered (observable outcomes, per the repo's test rules) and the command that runs them. Never write test implementations or prescribe "write a failing test, watch it fail" steps — the implementer knows how.
- **No placeholders.** Forbidden: "TBD", "TODO", "handle edge cases", references to types or functions that no task defines, "write tests for the above" without naming the behaviors. Pointing at an existing repo file to imitate is encouraged, not a placeholder.
- **Consistency.** Names, signatures and file paths must match across all tasks. Check this in the self-review.
- **Small increments.** Every task leaves the repo building and tests green, and ends with a commit. DRY, YAGNI, no speculative abstractions.
- **Boundaries.** List non-goals and files that must not be touched.
- **Evidence.** End with acceptance criteria and a final verification checklist (commands plus expected results), and the report format the implementer owes back.

### 4. Self-review before handing off

Re-read the finished file with fresh eyes and fix problems inline:

1. Spec coverage: every requirement maps to a task.
2. Placeholder scan: search the file for `TBD`, `TODO`, `handle edge cases`, references to undefined names.
3. Calibration scan: no test implementations, no "watch it fail" choreography, no transcribed imports/boilerplate; important types, functions, constants, algorithms, and state transitions appear as concrete code blocks rather than only prose.
4. Type and name consistency across tasks.
5. Every command is runnable as written from the stated directory.
6. The affected-files tree, its table and every task's `Files:` list name exactly the same files, with matching actions and indexes continuous from 1.

## Phase 2: choose the worker and spawn it

### 5. Ask which agent implements the plan

Read `<repo-root>/.orca/implementer-agent-selection.md` before presenting options. That per-repo file is the only source of truth for implementer engines; this skill intentionally has no built-in engine list. If it is missing, stop and tell the user to create it from [implementer-agent-selection-template.md](implementer-agent-selection-template.md). Do not fall back to remembered or hard-coded options.

The selection file defines a markdown table with these columns: `#`, `Option`, `--agent`, `--model`, `--effort`, and optionally `Verify`. Present exactly the options from the file, in file order, and wait for the answer. Do not choose for the user, and do not spawn anything before they answer.

Before spawning, follow the selected row's `Verify` instruction when it has one; otherwise verify the model id through that provider's current model-list mechanism. Treat every model id as unverified until then. If you cannot find a matching id, say so, show the user what is available and ask which to use. Never silently substitute another model. If the user picks "Other", map it to an agent id from `orca agent installed --json` and ask for the model id.

Also read `<repo-root>/.orca/orca-plan-followup.md` before writing the dispatch spec or spawning. That per-repo file is the only source of truth for post-implementation follow-up and for whether the implementer must stay available after `worker_done`. If it is missing, stop and tell the user to create it from [orca-plan-followup-template.md](orca-plan-followup-template.md). Do not hard-code visual verification, review workers, or implementer lifetime into this skill.

### 6. Resolve the Orca CLI and check the runtime

Pick the executable once. `ORCA` below stands for it; substitute it before running anything.

- If `ORCA_CLI_COMMAND` is set, use its value.
- Otherwise, if `ORCA_DEV_REPO_ROOT` is set, use `orca-dev`.
- Otherwise, on Linux outside an Orca terminal, use `orca-ide` (bare `orca` there is the GNOME screen reader).
- Otherwise, use `orca`.

```text
ORCA status --json
ORCA agent installed --json
ORCA skills get orchestration
```

- `status` must report `result.app.running: true` and a ready runtime. Otherwise report the exact error and stop. Do not run `ORCA open` to retry.
- The chosen `--agent` id must appear in `agent installed`. If not, tell the user and offer the installed ones.
- Read the orchestration guide once. It is version-matched; if it disagrees with this skill, the guide wins. Use `ORCA orchestration worker-start --help` for flags.

### 7. Write the dispatch spec

Write a spec file with your file tool, next to the plan: `tmp/<dd-mm-yyyy>-<task-name>.spec.md`. Never use heredocs or here-strings. The spec must be self-contained:

```markdown
Implement the plan at <ABSOLUTE PATH TO PLAN>.

Read the whole plan first, then execute it task by task, in order. The plan specifies what to build, the exact semantics and data, what to test and how to verify — you decide the mechanical how (test structure, imports, glue code), following the repo conventions the plan names. Write tests for the behaviors the plan requires and run every verification command.

Constraints:
- Edit only the files listed in the plan's "Affected files" section (tree and table).
- Do not change the plan file.
- Commit after each task using the commit messages in the plan. Do not add AI or tool attribution to commits: no `Generated with`, `Co-Authored-By`, `Created by`, assistant/model credits, or similar trailers. If your harness adds attribution automatically, strip it before committing.
- If a step cannot be done as written, or you must decide something the plan does not cover, run `orca orchestration ask` with one specific question and wait for the answer. Do not guess.

Done means: every acceptance criterion in the plan is met and the final verification checklist passes.

When finished, report with worker_done: outcome, the commands you ran with their results, files changed, and any deviation from the plan. A non-zero exit from a verification command means the task failed; report it, do not hide it.
```

### 8. Spawn the worker

Build the command from the selected row:

```text
ORCA orchestration worker-start --environment local --spec-file <spec path> --worktree current --agent <agent> --model <model> --effort <effort> --json
```

- Use `--worktree current` by default, because the plan lives in untracked `tmp/`. Use `--worktree new-child --name <short-name>` only if the user asked for isolation; the worker still reads the plan by its absolute path.
- Always pass the selected row's `--agent`. Pass `--model` only when the row's model is not `—`; pass `--effort` only when the row's effort is not `—` and a model is present (`--effort` requires `--model`).
- Follow `.orca/orca-plan-followup.md` for implementer lifetime. Finished workers close on their own unless `--keep-open` is passed, so if the follow-up file requires the implementer to remain available for fixes, add `--keep-open` now — it is too late after `worker_done`.
- Add `--task-title "<task name>"` for a readable Run.
- If `worker-start` fails, do not rerun it. Read `failedStage` and the printed recovery steps, and load `ORCA skills get orchestration --reference references/recovery-and-cleanup.md`. If the outcome is unknown, check `ORCA orchestration worker-list --environment local` before anything else. A missing CLI for the agent shows up as an `agent_readiness` timeout.
- If the receipt has `next`, follow it.

### 9. After spawning

- Tell the user: plan path, spec path, agent and model, worktree, Run and dispatch ids from the receipt.
- **End your turn.** Orca wakes you when the worker reports. Never poll, sleep-loop, or watch the terminal.
- When woken: read `worker_done` (use `ORCA orchestration worker-read --dispatch <dispatch_id>` if you need more output). Answer a `question` with `ORCA orchestration reply --id <message_id> --body "<answer>"` only if the plan or the user's instructions settle it; otherwise ask the user first. For an `escalation`, follow the stop-reason guidance in the orchestration guide.
- Report per task: outcome, evidence, open blockers. Summarize the worker's evidence; rerun checks only if something is missing or contradictory.

## Phase 3: follow the repo-specific plan follow-up

### 10. Run the follow-up contract

When the implementer reports `worker_done`, re-read `<repo-root>/.orca/orca-plan-followup.md` and execute it exactly. The file is per-repo operational configuration, not optional prose. It may say there is no follow-up; otherwise it defines which verification or review workers to spawn, which instruction files those workers must read, and how findings return to the implementer.

Apply these semantics unless the repo file explicitly overrides them:

- Do not close, stop, release, or otherwise discard the implementer while follow-up verification is running if the file says the implementer must remain available. Forward actionable findings back to the implementer dispatch with `ORCA orchestration send --to dispatch:<implementer-dispatch-id>` and wait for the implementer's fix report.
- Verification worker specs must be self-contained: include the absolute plan path, implementer outcome, files changed, relevant acceptance criteria, what evidence to collect, and the exact repository instruction file to read. Do not paste a stale copy of an instruction file when the repo file can be read live.
- Use the agent/model/effort configured in the follow-up file. Omit `--effort` when it is `—` or unsupported. Verify model ids before spawning, as with implementer models.
- If verification passes, report implementation and verification evidence together. If it fails, send the findings to the implementer for fixes, then repeat the configured verification loop. Ask the user when a finding is ambiguous or outside the plan.
- Never silence a verification failure because implementation already committed. The follow-up is part of done.

## Never

- Implement the plan yourself, or start the worker before the user picks one.
- Leave placeholders in the plan, or point to files the plan does not list.
- Use a different model than the user chose.
- Treat implementer `worker_done` as final when `.orca/orca-plan-followup.md` requires verification or a fix loop.
- Poll, or steer a worker through its terminal; use `orchestration send`.
- Commit the plan or spec files from `tmp/`.
