# Orca plan follow-up template

Copy this file to `<repo-root>/.orca/orca-plan-followup.md` and edit it for that repository. The `create-orca-plan` skill reads the per-repo copy before spawning the implementer and again after the implementer reports `worker_done`.

This file is operational configuration for the coordinating agent. Write exact worker engines, instruction files, lifecycle rules, and completion criteria. Do not leave placeholders in the per-repo copy.

Rules:

- Keep the section headings exactly as written so the invoking agent can rely on them.
- `Keep implementer available` controls implementer lifetime. If `yes`, the coordinator must pass `--keep-open` when spawning the implementer and must not discard the implementer while follow-up workers are running.
- One worker row is one follow-up worker. `—` means omit the flag.
- `Verify` says how the invoking agent must verify the model id before spawning. Keep it current when providers rename models.
- If the repository needs no follow-up, say so explicitly under `Follow-up workers` and `Fix loop`; do not leave the sections blank.

## Implementer lifecycle

Keep implementer available after `worker_done`: `<yes/no>`

<Explain when the implementer may be closed, released, or left open. If the implementer must remain available for fixes, say that explicitly.>

## Follow-up workers

| # | Worker | When | `--agent` | `--model` | `--effort` | Verify |
|---|--------|------|-----------|-----------|------------|--------|
| 1 | <human-facing name> | <when to spawn> | `<agent>` | `<model or —>` | `<effort or —>` | <how to verify the model id> |

### Worker 1 instructions

<Exact instructions for the coordinator when writing the worker spec: which repository instruction file the worker must read, what evidence it must collect, what it may edit, and what it must report. Reference live repository files instead of copying their contents here.>

## Fix loop

<Describe exactly what happens when a follow-up worker finds problems: which findings go back to the implementer, how the coordinator sends them, whether the same or a fresh verifier reruns, and when the loop stops.>

## Completion criteria

<Define when the whole plan-follow-up workflow is done. Include what the coordinator must report to the user.>
