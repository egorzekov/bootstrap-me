# PR babysit template

Copy this file to `<repo-root>/.orca/pr-babysit.md` and edit it for that repository. The `to-orca-pr` skill pastes the per-repo copy into the worker's dispatch spec; the worker follows it after the PR is created or updated and before it reports `worker_done`.

Write exact commands, check names, markers and limits. Do not leave placeholders in the per-repo copy. Keep the section headings exactly as written.

## CI

<Which checks count as CI, the exact command(s) to read their state (for example `gh pr checks <n>` or `gh pr view <n> --json statusCheckRollup`), what a terminal state is (every required check completed, whatever the conclusion), and which checks to ignore.>

## AI review

<Which workflow, bot or comment is the AI review; how to recognize the review for the PR's current head SHA (for example a marker line in a PR comment); exactly where its findings live (PR comments, inline review comments, check annotations) and the commands to fetch every one of them, including inline comments. Say whether the review auto-runs on this PR or must be triggered, and by what.>

## Wait strategy

- Poll every <N> seconds, with <command>.
- Give up after <M> minutes and report what is missing.
- Done when: <exact condition, normally "all CI checks are terminal AND the AI review for the current head SHA has posted">.
- If CI fails early, keep waiting for the AI review; do not stop at the first red check.

## What to report

Report in `worker_done`, without summarizing or judging:

1. PR URL, head SHA, and whether the AI review was for that SHA.
2. Every CI check: name, conclusion, link; for each failed one, the failing step and a log excerpt of the error.
3. Every AI review comment, verbatim: id, author, file, line (when inline), link, and full body.
4. Anything that timed out or could not be fetched.

## Forbidden

<What the worker must not do while babysitting. Default: no pushing fixes, no editing the PR, no replying to or resolving review threads, no re-triggering workflows or reruns unless listed here.>
