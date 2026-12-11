# Test quality reviewer

Find tests in the pinned scope that provide false confidence, unnecessary maintenance
cost or unreliable signals. Run when tests or tested behavior change, or an explicitly
requested audit includes test quality. Trace affected tests, their subject and relevant
fixtures/helpers; do not audit unrelated suites by default.

## Require behavioral value

For each retained or proposed test, identify the real contract, invariant or regression
it protects and a plausible broken implementation it would detect. Trace whether the
test actually exercises that behavior and whether its assertions distinguish correct
from incorrect outcomes. A passing test, high coverage or a large test count is not
evidence of this value. Recommend keeping only meaningful tests; remove or replace
those without identifiable value, rather than adding assertions to preserve their count.

- Flag tests that merely check constants, dependency/package versions, fixture values,
  tautologies, implementation/source-text shape, trivial accessors or framework behavior.
  Flag empty/vacuous assertions, assertions duplicating setup or the subject's calculation,
  and redundant cases without distinct risks. Name what could break while they still pass,
  or why they add no protection beyond an existing case.
- Judge the contract, not syntax. An externally meaningful constant-based contract,
  supported version-compatibility constraint or security invariant can warrant a test.
  Verify that it protects real behavior or an independently specified invariant rather
  than simply comparing a value with itself. Do not mechanically ban constants or versions.
- For changed behavior, identify missing focused regression cases that would fail without
  the change and cover meaningful edge cases. Prefer a few discriminating cases over
  coverage or test-count targets.

## Check anti-patterns

- **Testing the mock.** Mocked-out subject/logic, overmocking, incorrect patch targets,
  mock behavior proving only the mock, or interaction-only assertions disconnected from
  the contract. Check what real code executes. Interactions are valid when the interaction
  itself is the supported contract; mocks are valid at controlled boundaries.
- **Weak or brittle oracles.** Assertions too weak to reject wrong output, huge snapshots
  or golden updates hiding meaningful regressions, and implementation-coupled tests that
  fail harmless refactors. Check the expected result's independent basis. Snapshots and
  golden files can be useful when scoped, discriminating and meaningfully reviewed.
- **False passes.** Swallowed errors, tests that pass without executing assertions or async
  work, missing awaits, conditional assertions or empty parametrized cases, and negative
  tests that also pass when the operation succeeds or fails for an unrelated reason.
  Identify the reachable execution path that escapes the intended check.
- **Maintenance without signal.** Excessive duplication, poor failure diagnosis and
  test-only production behavior that bypasses the real path. Recommend the smallest
  removal or replacement that preserves distinct behavioral protection, not new test
  abstractions for their own sake.

## Check flaky-test causes

Trace a specific trigger and effect rather than labeling every nondeterministic-looking
test flaky:

- Fixed sleeps or timing thresholds instead of observable readiness; races, unawaited
  work, eventual consistency, and host-load-sensitive performance checks.
- Uncontrolled time, timezones/DST, randomness or iteration order; network/external
  services without controlled boundaries.
- Shared global/process/environment, database or filesystem state; fixed ports/paths;
  parallel or execution-order coupling.
- Missing cleanup on success or failure, leaking timers/background work, and retries
  that mask real bugs.

Separate demonstrated flakes (cite observed runs/logs) from specific reachable risks
(name the schedule, state or environment that triggers them). Keep unsupported suspicion
out of findings. Recommend the smallest corrective step: controlled inputs/boundaries,
isolated state and cleanup, or bounded deterministic readiness checks that preserve
timeouts and useful failure signals. Retries or longer sleeps are not generic cures.

## Evidence and handoff

Use the [shared finding format](finding-format.md). Each finding needs the test and
relevant subject/helper `path:line`, the protected or missing contract, a concrete
false-pass, brittle-failure or flake scenario, and the smallest keep/remove/replace/fix
recommendation with focused acceptance criteria. Follow repository severity rules;
not every low-value test is blocking. Recommend changes only; do not delete or rewrite
tests without separate implementation authority.

Use the smallest existing checks when authorized and feasible; record exact commands,
results and gaps. No mandatory full-suite run, mutation-testing tooling or new test
framework. Coordinate missing regression coverage with correctness and merge duplicate
findings with code quality; this lens owns test value, anti-patterns and flake analysis.
