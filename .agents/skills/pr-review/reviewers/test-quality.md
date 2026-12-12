# Test quality reviewer

Find tests that provide false confidence, unnecessary maintenance or unreliable signals.
Trace the affected tests through their subject, fixtures and helpers.

## Require behavioral value

Name the contract, invariant or regression each kept or proposed test protects and the
plausible broken implementation it would catch. Trace what actually executes and whether
assertions distinguish outcomes. Passing, coverage and test count do not establish value.

- Flag tests that only repeat constants, package versions, fixtures, source shape, trivial
  accessors, framework behavior, setup or the subject's calculation. Flag redundant cases
  without a distinct risk; name what could break unnoticed or what already covers it.
- Keep independently specified contracts, including meaningful constants, compatibility
  versions and security invariants; reject self-comparisons, not syntax.
- Recommend removing or replacing low-value tests, not preserving their count. For changed
  behavior, prefer a few focused regression and meaningful edge cases that fail without the fix.

## Check anti-patterns

- **Testing the mock:** Mocked-out logic, overmocking, wrong patch targets or interaction-only
  assertions. Verify real code runs; controlled-boundary mocks and contractual interactions are valid.
- **Weak or brittle oracles:** Vacuous assertions, oversized snapshots/golden updates and
  tests that break on harmless refactors. Check independent expectations; keep scoped,
  discriminating snapshots and goldens when meaningfully reviewed.
- **False passes:** Swallowed errors, unawaited work, conditional/skipped assertions or empty
  parameter sets, and negative tests that pass on success or unrelated failure. Trace the escape path.
- **Maintenance without signal:** Duplication, poor failure diagnosis and test-only bypasses
  of production paths. Preserve distinct protection without needless abstractions.

## Check flaky-test causes

- Sleeps/timing thresholds, races, unawaited work, eventual consistency and host load.
- Uncontrolled clocks, timezones/DST, randomness, iteration order and external services.
- Shared global/process/environment, database or filesystem state; fixed ports/paths;
  parallel and execution-order coupling.
- Missing cleanup on success or failure, leaked timers/background work and masking retries.

Name the trigger and failure effect; distinguish observed runs/logs from reachable schedules,
state or environments. Prefer controlled inputs, isolated state and cleanup, or bounded observable
readiness with useful timeouts and diagnostics. Retries and longer sleeps are not generic cures.

Use the [shared finding format](finding-format.md). Cite both test and relevant subject/helper
locations; show the protected or missing contract and the concrete false pass, brittle failure
or flake. Recommend the smallest keep/remove/replace/fix with focused acceptance criteria.
Use the smallest authorized existing checks and record exact commands, results and gaps;
no mandatory full suite, mutation tooling or new framework.
