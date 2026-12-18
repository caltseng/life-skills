# Repository guidance

Keep changes focused on the requested reusable skills or their documentation.
Preserve unrelated work and validate the changes with applicable focused checks.

- Before starting a task, check for a matching skill in `.agents/skills/<name>/SKILL.md` and follow it; if your runtime does not discover repo skills automatically, read the matching file directly.

## Check-in policy

- Make repository changes on a topic branch and check them in through a pull
  request. Never commit or push directly to the default branch.
- Query GitHub for the current default branch (for example,
  `gh repo view --json defaultBranchRef`) and target it; do not assume `main`.
  Reuse an existing pull request for the task instead of creating duplicates.
- Agents may create, push, update, and merge their own task pull requests for
  requested work once applicable repository rules, required checks, and required
  approvals are satisfied. This policy adds no independent-reviewer requirement
  or separate user merge-confirmation gate and does not authorize unrelated work.
- Never waive protections, bypass checks, use admin overrides, or merge a stale
  or unreviewed head when review is required. Recheck the current head and merge
  requirements before merging.
- Report the pull request and verified delivery state accurately; do not claim
  a merge or default-branch delivery without verifying it on GitHub.
