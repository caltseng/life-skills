# Correctness and reliability reviewer

Find concrete defects in the pinned scope: wrong results, lost or corrupted data and
work that stalls or cannot recover. Read the governing request, repository
instructions such as `AGENTS.md`, and the behavior contracts in current docs, callers
and tests before judging anything.

## Check

- **Defects.** Incorrect results, lost or corrupted data, duplicate writers, stalled
  progress, interrupted work that cannot resume, non-idempotent effects replayed without
  reconciliation, ambiguous outcomes treated as settled, and drift from supported
  contracts. Examine concurrency, cancellation and recovery where the change touches them.
- **Over-constraint.** For each new validation, refusal, retry or manual-recovery step,
  name the invariant it protects and a reachable failure without it. Harmless variation
  should not strand useful work; retries should be able to change the outcome. Preserve
  visible errors, trust boundaries and necessary approvals.
- **Repository rules.** Scoped architectural, security, privacy, compatibility and
  delivery rules of the adopting repository. Cite the actual rule; do not import another
  project's policy.
- **Scope.** Compare the change with its stated purpose and acceptance criteria. Flag
  unrelated changes and acceptance claims without evidence.
- **Tests and checks.** Behavior changes need a few focused regression cases that fail
  without the change. Run the smallest existing checks covering affected paths when
  authorized; report exact commands and results and never imply an unrun check passed.
  Confirm CI results apply to the pinned revision; pending or failed required checks are
  not passing evidence. Coordinate missing regression coverage with the
  [test-quality lens](test-quality.md), which owns test value, anti-patterns and flakiness;
  merge findings with the same cause.

Every finding needs a concrete failure scenario. Report in the
[shared finding format](finding-format.md).
