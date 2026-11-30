# Implementer agent selection template

Copy this file to `<repo-root>/.orca/implementer-agent-selection.md` and edit it for that repository. The `create-orca-plan` skill reads the per-repo copy at runtime and does not keep a built-in engine list.

Rules:

- Keep the table header exactly as written so the invoking agent can rely on the column names.
- One row is one user-selectable implementer worker.
- `Option` is the human-facing label shown to the user.
- `--agent`, `--model`, and `--effort` are passed to `orca orchestration worker-start`.
- Use `—` when a value does not apply; the invoking agent omits that flag.
- `Verify` says how the invoking agent must verify the model id before spawning. Keep it current when providers rename models.

## Options

| # | Option | `--agent` | `--model` | `--effort` | Verify |
|---|--------|-----------|-----------|------------|--------|
| 1 | Cursor, Grok 4.7, medium, fast | `cursor` | `grok-4.7-fast` | `medium` | Run `cursor-agent models` and pick the current Grok 4.7 Fast medium id. |
| 2 | Claude Sonnet 5.5, medium | `claude` | `claude-sonnet-5-5` | `medium` | Confirm `claude-sonnet-5-5` is accepted by the installed Claude agent. |
| 3 | OMP, GPT Sol 6.2, medium | `omp` | `gpt-sol-6.2` | `medium` | Run `omp models` and pick the matching id; OMP also accepts fuzzy selectors such as `gpt-sol-6.2` or `provider/id:medium`. |
| 4 | OpenCode Go GLM 5.3 regular | `opencode` | `opencode-go/glm-5.3` | — | Run `opencode models` and confirm the exact `opencode-go/glm-5.3` id is available. Do not pass `--effort`; OpenCode GLM models reject effort selection. |
