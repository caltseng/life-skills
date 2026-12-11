# Port and rewrite parity reviewer

Use when a replacement implementation exists for an old one, such as a Go server
replacing a Python server. Verify the replacement can take over with nothing lost,
then review it as if the old code were already deleted.

## Establish both sides

Identify the old and new implementations, their entry points and the cutover plan.
List the old implementation's supported behavior from its code, tests, docs and
callers: endpoints or commands, inputs and outputs, error handling, configuration,
persistence formats, background jobs and side effects.

## Check parity in code

- **Features.** For each supported behavior, cite where the replacement implements it,
  or report it missing. Compare in code and tests, not by name alone.
- **Contracts.** Same wire and file formats, status and error codes, defaults,
  ordering, limits and time zones, unless a documented decision changed them.
- **Fixes and changes since the port started.** Read the old implementation's history
  from the port's start, or the requested window, and check that every bug fix and
  behavior change is reflected in the replacement. Cite the old commit or PR for each gap.
- **Tests.** Old regression cases have equivalents, or the gap is reported.

## Review the replacement alone

Assume the old code is deleted. Report compatibility shims, adapters, dual paths and
translation layers that exist only to mirror the old structure, logic copied where the
new language or framework already provides it, and helpers that should be reused
instead of reimplemented.

Report in the [shared finding format](finding-format.md). Mark intentional, documented
differences as such instead of reporting them as gaps.
