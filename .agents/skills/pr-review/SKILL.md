---
name: pr-review
description: Review a pull request at its exact head, prioritizing simplicity, reliability and correctness under the adopting repository's instructions and required checks. Use for code, documentation, plan and test-only PR reviews; provide evidence-based blocking or follow-up findings without granting merge authority.
---

# Pull request review

Read the governing user request and applicable repository instructions, including
`AGENTS.md` where present. Establish the supported requirements and behavior contracts
from current documentation, callers and tests. Cite applicable contracts in findings;
do not assume any particular project documents, language or delivery workflow exist.

## Pin the exact head

Record the PR's head SHA and actual target branch first. Fetch and inspect that exact
commit, comparing it with the merge base of its target branch rather than assuming
`main`. Bind findings, validation results, CI evidence and the review recommendation to
that SHA. If the head moves, restart the review for the new head; do not carry a clean
recommendation or passing checks forward as if they applied to the new revision.

Follow the repository's rules for reviewer eligibility, approval reuse and required
checks. Confirm that check results apply to the pinned head, or to the associated test
merge commit when the repository requires that form of validation. Pending, failed or
unavailable required checks are not passing evidence.

## What matters most

1. **Simplicity.** Is this the smallest design that meets supported requirements, keeps
   state correct and lets interrupted work resume? For each new abstraction, setting,
   gate, state or helper, ask what concrete problem it solves today. Prefer existing
   mechanisms on the target branch over parallel ones. Identify code that can be removed
   or consolidated without losing correctness. Evidence-backed over-engineering is a
   finding, not a style nit.
2. **Reliability without over-constraining.** For each new validation, refusal, retry or
   manual-recovery requirement, identify the supported invariant it protects and a
   concrete reachable failure without it. Harmless variation should not strand useful
   work. Prefer scoped recovery where safe and retries only when they can change the
   outcome; preserve visible errors, trust boundaries and necessary approvals.
3. **Correctness.** Report concrete defects with `path:line` and a failure scenario:
   incorrect results, lost or corrupted data, duplicate writers, stalled progress,
   interrupted work that cannot resume, non-idempotent effects replayed without
   reconciliation, ambiguous outcomes treated as settled, or drift from supported
   contracts. Examine concurrency, cancellation and recovery where affected.
4. **Applicable repository rules.** Check scoped constraints and existing architectural,
   security, privacy, compatibility and delivery requirements. Cite the actual rule or
   contract a finding violates rather than importing another project's policies.

## Complexity-killer pass

Apply the [complexity-killer skill](../complexity-killer/SKILL.md)'s evidence-based
method at the pinned head. Keep the pass proportionate to the PR: trace affected paths
and their aggregate interactions with existing callers, state, checks and gates, not
just each addition in isolation. For documentation, plan or test-only changes, examine
the contracts or constraints they introduce; do not turn every review into a
repository-wide audit. No new agents, dependencies or framework are required.

Challenge speculative edge cases, obsolete compatibility, unnecessary blockers,
duplicated state/checks and avoidable indirection. Preserve essential correctness,
security, authorization, privacy, concurrency, idempotency, data-preservation and
recovery safeguards; rarity or a passing happy path does not justify removing one.
Require concrete reachable evidence, the supported requirement or invariant, and a
simpler alternative naming behavior preserved and removed. Fold supported findings
into the output below, including focused validation and material uncertainty. Keep
unsupported suspicions separate and say when there are no supported findings. This
pass adds no approval gate or implementation authority.

## Scope and validation

- Compare the PR with its stated purpose and applicable acceptance criteria. Flag
  unrelated scope and acceptance claims without evidence. Use an implementation plan
  only if the adopting repository requires one; do not invent documents or gates.
- Behavior changes need a few focused regression cases that would fail without the
  change and cover meaningful edge cases. Prefer deterministic tests using existing
  repository tooling; do not test only constants or restate the implementation.
- Run the smallest existing checks covering the affected paths when authorized and
  feasible. Follow repository requirements for broader and end-to-end validation.
  Report exact commands, results and gaps; never imply an unrun check passed.

## Recommend, do not authorize

State the reviewed SHA and scope. Rank actionable findings by impact as **blocking**
or **follow-up**, following repository severity conventions where present. Give each
finding an exact `path:line` or range, the concrete failure scenario, requirement and
evidence, simplest fix direction, and focused validation. Skip style nits, combine
findings with the same cause and label material uncertainty.

- **Changes requested:** identify supported blocking defects and the smallest coherent
  correction. Prefer removing unnecessary code or constraints over adding machinery.
- **No blocking findings:** say so explicitly, while separately reporting follow-ups
  and required checks or approvals that are pending, failed or unverified.

A review recommendation is evidence, not permission to approve, merge or bypass
required checks. Execution requires separate authority and compliance with the adopting
repository's review and delivery rules. Do not impose a fixed number of review rounds,
waive unresolved blockers after repeated rounds, or implement findings unless requested.
