---
name: to-orca-pr
description: Spawn an Orca PR-delivery worker (always the Grok CLI harness, Grok 4.7, medium effort) to run the repository's `/to-auto-pr` flow for the current branch, then babysit the PR per the repo's `.orca/pr-babysit.md` until CI and the AI review are in; the main agent then investigates every review comment and reports to the user. Use when the user says "to-orca-pr", wants this branch delivered to a PR, or wants PR creation/update delegated to an Orca worker.
---

# To Orca PR

Spawn an Orca worker to deliver the current branch to a pull request. Do not commit, push, create or update the PR, or run `/to-auto-pr` in this session yourself.

## Worker engine

Fixed, no selection and no per-repo override:

| `--agent` | `--model` | `--effort` |
|-----------|-----------|------------|
| `grok` | `grok-4.7` | `medium` |

This is the Grok CLI harness (Orca agent `grok`) running Grok 4.7 at medium effort, never a `-fast` or other variant. Before spawning, run `grok models` and confirm `grok-4.7` is listed. If it is missing or renamed, tell the user and stop; never substitute another model or effort.

## Babysit instructions

Read `<repo-root>/.orca/pr-babysit.md`. That per-repo file is the only source of truth for how the worker waits for CI and the AI review after the PR exists (what counts as CI, which comment or check is the AI review, polling and timeout, what to collect). If it is missing, stop and tell the user to create it from [pr-babysit-template.md](pr-babysit-template.md). Do not invent babysit rules. `.orca/` may be git-ignored and absent in other worktrees, so paste the file's contents into the dispatch spec instead of referring to its path.

## Coordinator context brief

Before writing the dispatch spec, compose a 50-200 line implementation context brief from the current conversation and worktree history. This brief is mandatory: the PR worker uses it to understand intent before running `/to-pr-description`. Synthesize it; do not paste a raw transcript or pad with filler.

Include, when relevant:

- the user's requirements and accepted scope
- use cases, edge cases, and rejection paths
- main design ideas and important tradeoffs
- key implementation decisions and invariants
- verification already performed by the main agent
- known limitations, follow-ups, and anything the PR reviewer should understand

If the conversation does not contain enough context to write this brief, ask the user for the missing context before spawning the worker.

## 1. Resolve the Orca CLI and check the runtime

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
- `grok` must appear in `agent installed`. If it does not, tell the user, show the installed agents, and stop.
- Read the orchestration guide once. It is version-matched; if it disagrees with this skill, the guide wins. Use `ORCA orchestration worker-start --help` for flags.

## 2. Write the dispatch spec

Create `tmp/` when needed. Write the spec with your file tool to `tmp/<dd-mm-yyyy>-to-orca-pr.spec.md`; if that file exists, add `-2`. Never use heredocs or here-strings. The spec must be self-contained except for the two repository skill names, which are stable across repos:

```markdown
Run the repository skill `/to-auto-pr` as if the user invoked it, in this worktree, except where this spec explicitly extends base-sync conflict handling.

`/to-auto-pr` owns the branch-to-PR delivery workflow. It uses `/to-pr-description` for the PR body and recommended title. Invoke or follow those skills by name; do not recreate, inline, or expand their contents here.

## Coordinator context brief

<paste the 50-200 line implementation context brief here>

Use this brief as intent context when `/to-auto-pr` and `/to-pr-description` create the PR title and body. The diff remains the source of truth for what changed: do not copy the brief verbatim, and do not claim behavior that is not visible in the diff.

Constraints:
- Follow `/to-auto-pr` except for the conflict-handling extension below. If it requires a branch-name decision or another user decision, run `orca orchestration ask` with one specific question and wait for the answer. Do not guess.
- Invoking this workflow is permission to commit and push within the current branch/worktree.
- Do not rewrite history or force-push a branch that already exists on the remote, and never use `--no-verify`. Rewriting never-pushed local history as part of the commit-message hygiene audit below is permitted — nothing exists on the remote, so no force-push is involved.
- Do not run local lint, typecheck, tests, or smoke checks when `/to-auto-pr` says CI owns them.
- If `/to-auto-pr` or `/to-pr-description` is unavailable in this repo, stop and report that the required repository skill is missing.

## Commit-message hygiene audit

Before the base sync and before pushing anything, audit the messages of every commit in the branch range against the repo's conventions. `/to-auto-pr` Step 2 states the convention; the base branch's recent `git log` is the ground truth.

```bash
git log <base>..HEAD --format='%H %B'
```

Look for tool-attribution trailers — `Generated with …` lines, `Co-Authored-By:`/`Co-authored-by:` lines naming an agent or AI tool, AI-tool signoffs — in a repository whose history carries none.

Run this audit **before** the base-sync merge: the branch is still a simple linear chain then, so a message-only rewrite is clean. After a merge the rewrite entangles base history.

- **Branch never pushed** (no remote head, no open PR): rewrite the messages locally to strip the violating trailers. Use a message-only rewrite (`git filter-branch --msg-filter` or equivalent), never touch tree content, and afterwards verify the tree is unchanged — `git diff <pre-rewrite-tip> <new-tip>` must be empty. Then continue the normal flow.
- **Branch already pushed or an open PR exists**: stripping means rewriting published history. Run `orca orchestration ask` with the violating commits, the evidence, and your recommended resolution; wait for the answer. Never strip silently in this case.
- If the topology is not a simple linear chain on top of the base (merges, stacked branches), do not guess — ask.

## Base-sync conflict handling

When `/to-auto-pr` syncs the branch with its base branch, whether by merge or rebase, handle conflicts this way:

1. Inspect every conflicted file before resolving anything.
2. Resolve conflicts you can decide confidently from the code, the coordinator context brief, and nearby conventions. Never resolve a whole file or wholesale hunk with ours/theirs unless the main engine explicitly approves that exact resolution.
3. Keep a conflict-resolution log: each conflicted file, what the conflict was about, the resolution chosen, and why.
4. For a complicated conflict — semantic ambiguity, overlapping behavior, schema/save-format risk, architectural overlap, or uncertainty about product intent — run `orca orchestration ask` before resolving it. Include the conflicted paths, the competing behaviors, the relevant context, your recommended resolution, and one exact question. Wait for the main engine's answer, apply it, then continue the regular `/to-auto-pr` flow.
5. If the answer does not resolve the conflict, leave the worktree in a safe state and report the blocker. Do not guess.
6. After conflicts are resolved or if there were none, continue the normal `/to-auto-pr` flow.

## Babysit phase

Once `/to-auto-pr` has created or updated the PR, do not report yet. Follow the babysit instructions below until they say you are done, then report once with worker_done. Polling is expected here (use the cadence in the instructions). Babysitting is read-only: do not push fixes, edit the PR, reply to or resolve review threads, or re-trigger workflows unless the instructions say so.

<paste the full contents of `.orca/pr-babysit.md` here>

Done means `/to-auto-pr` has completed its own report, a PR was created or updated, and the babysit instructions' completion condition is met (or a timeout or blocker is clearly reported).

When finished, report with worker_done: outcome, PR URL if any, the commands you ran with their results, files committed and pushed, the hygiene-audit result (`Hygiene audit: clean` or the list of stripped commits with their original trailers), the complete conflict-resolution log (or `Conflicts: none`), the babysit report exactly as the instructions require (CI results and every AI review comment verbatim with author, file, line and link — do not summarize or judge them), and any deviation or blocker. A non-zero exit from a required command means the task failed; report it, do not hide it.
```

## 3. Spawn the worker

```text
ORCA orchestration worker-start --environment local --spec-file <spec path> --worktree current --agent grok --model grok-4.7 --effort medium --task-title "Deliver branch to PR" --json
```

- Always pass `--agent grok --model grok-4.7 --effort medium`.
- Always use `--worktree current`: the purpose of this skill is to deliver the branch and uncommitted work in the current worktree.
- If `worker-start` fails, do not rerun it. Read `failedStage` and the printed recovery steps, and load `ORCA skills get orchestration --reference references/recovery-and-cleanup.md`. If the outcome is unknown, check `ORCA orchestration worker-list --environment local` before anything else. A missing agent CLI shows up as an `agent_readiness` timeout.
- If the receipt has `next`, follow it.

## 4. After spawning

- Tell the user: spec path, the agent and model (`grok`, `grok-4.7`, effort `medium`), worktree, Run and dispatch ids from the receipt. Mention that the worker reports only after CI and the AI review are in, so it can take a while.
- **End your turn.** Orca wakes you when the worker reports. Never poll, sleep-loop, or watch the terminal.
- When woken: read `worker_done` (use `ORCA orchestration worker-read --dispatch <dispatch_id>` if you need more output). If the worker asks a branch-naming, conflict-resolution, or other user-decision question, answer it yourself only when the coordinator context brief or the user's instructions settle it; otherwise ask the user first. Reply with `ORCA orchestration reply --id <message_id> --body "<answer>"`. After a conflict-resolution answer, the worker should continue the regular `/to-auto-pr` flow.
- Report the worker's PR URL, evidence, complete conflict-resolution log (or that there were no conflicts), hygiene-audit result, CI status per check, and blockers. Rerun checks only if something is missing or contradictory.
- **Investigate every review comment yourself before replying to the user.** For each AI review comment in the worker's report, read the referenced code in the worktree (and run read-only commands such as `git diff <base>...HEAD` or grep when needed), decide whether the comment is correct, and report it in this exact shape:

  ````markdown
  ### <n>. <short title> — <file>:<line> (<link>)
  **Reported:** <the original description, verbatim from the comment>
  **Valid:** yes | no | partly — <evidence from the code, one to three sentences>
  **How to fix:**
  ```<lang>
  <concrete code example of the fix: before/after or the changed snippet>
  ```
  **Blast radius:** <files touched and approximate LOC changed, plus anything else affected: callers, tests, types, other packages>
  ````

  For an invalid comment, still give Reported and Valid with the evidence; replace the fix with a one-line reason to dismiss it and a blast radius of `none`. Keep the reviewer's severity order.
- For each failed CI check, add a short entry: check name, failing step, the likely cause from the log excerpt, and the same fix and blast-radius lines when it is a code problem.
- End with a one-line status: CI green/red, number of valid vs invalid review comments, and which fixes the user wants. Do not apply any fix, push, or reply on the PR until the user confirms.

## Never

- Deliver the branch yourself instead of spawning the worker.
- Use any agent, model, or effort other than `grok` / `grok-4.7` / `medium`, or use a `-fast` variant.
- Spawn the worker without the repo's `.orca/pr-babysit.md` pasted into the spec, or write babysit rules yourself.
- Relay review comments to the user without investigating each one, or omit the original description, validity, fix example or blast radius.
- Apply review fixes or push to the PR before the user confirms.
- Inline or duplicate the contents of `/to-auto-pr` or `/to-pr-description`; refer to those stable repository skills by name.
- Spawn the worker without the 50-200 line coordinator context brief.
- Hide or omit conflict resolutions or hygiene-audit results from the final report.
- Push a branch without running the commit-message hygiene audit first.
- Poll, or steer the worker through its terminal; use `orchestration send`.
- Commit the spec file from `tmp/`.
