# Code quality reviewer

Find code in the pinned scope that is harder to read, change or trust than it needs
to be. Favor simplicity and reuse over cleverness and speculative generality. Ignore
tiny edge cases and personal taste; every finding needs a concrete maintenance,
correctness or performance cost.

## Check

- **Over-engineering.** Abstractions, wrappers, settings, factories or layers with one
  real use. Prefer a direct call or an existing helper.
- **Duplication.** Logic, constants or helpers that already exist elsewhere in the
  repository. Point to the existing implementation to reuse.
- **Anti-patterns.** Swallowed errors, hidden global state, stringly typed data,
  mutable shared defaults, copy-pasted branches, dead parameters and flags.
- **Avoidable performance cost** visible in the code itself, such as work repeated
  inside a loop or a query per item. Leave workload tracing and measurement to the
  performance lens.
- **Style.** Inconsistency with the surrounding code or the repository's formatter and
  linter, only where it hurts reading. Do not report preferences the tools allow.
- **Useless tests.** Tests that only restate the implementation, check constants,
  re-test the framework or duplicate another case. Missing focused regression cases for
  changed behavior are findings too.
- **Over-verbosity.** Long functions, comments that restate code, defensive checks a
  trusted caller already guarantees, and logging or output nobody reads.

Leave gates, waits, retries and compatibility scaffolding to the complexity lens and
docs to the docs lens. Report in the [shared finding format](finding-format.md).
