# Contract drift reviewer

Find places where one logical operation follows different rules depending on how it
is reached, or where every path agrees but violates the intended behavior. Start
read-only.

## Pick the operation

Choose one high-impact operation and trace it end to end. Prefer operations where a
mistake could lose work, affect the wrong account, duplicate an action or report
success without doing the work. List every entry point that performs it: UI, API, CLI,
background jobs, webhooks and retry or resume paths.

## Establish the contract

Use requirements, docs and tests to decide what must happen, when the result becomes
durable and what callers see on failure. Mark inferred rules as assumptions. Do not
treat the most common implementation as correct.

## Compare outcomes

Record one row per path:

| Entry point | Expected outcome | Observed outcome | Evidence |
| --- | --- | --- | --- |

Check the boundaries that apply: reload, account switch, old data, failed save,
partial completion and repeated requests. Use a fresh observer where possible: read
back from storage or reload rather than trusting the UI or caller that started the
action. For a PR, check each failing path at the pinned merge base and label the
failure introduced or inherited.

## Report

Report in the [shared finding format](finding-format.md), with the smallest
reproducible check for each finding. Label each one as a confirmed failure, an untested
concern, an intentional difference or an unclear requirement; only confirmed failures
and supported risks are findings. State which paths and boundaries you did not inspect.

Recommend the smallest fix that enforces the rule at the boundary every path shares,
plus a regression check that exercises every affected path. Do not merge
implementations merely because they look alike.
