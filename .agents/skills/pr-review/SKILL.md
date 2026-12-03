---
name: pr-review
description: Review a pull request at its exact head for simplicity, reliability, correctness and performance, with a scoped UI reviewer for UI-affecting changes. Use for code, documentation, plan and test-only PR reviews under the adopting repository's rules; provide evidence-based findings without granting merge authority.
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

## Performance pass

At the pinned head, determine whether the changed reachable paths or contracts affect
performance. For performance-affecting changes, apply the
[performance-review skill](../performance-review/SKILL.md)'s method: establish supported
workload, scale and existing budgets; trace real callers and aggregate costs; separate
measured bottlenecks, structurally proven repeated work and hypotheses. Keep scope
proportionate and use focused existing validation when authorized; no benchmark is
mandatory for every PR. For non-performance-affecting changes, record why this pass
is skipped rather than inventing optimization work.

Reuse an applicable performance role in an already authorized review swarm; otherwise
perform the method within the existing review. Do not require a new agent for trivial
changes or create an orchestration framework. Fold supported findings into the normal
blocking/follow-up output, keeping suspected opportunities separate and preserving the
standalone method's behavior safeguards and evidence limits. Unsupported
micro-optimization is not a blocker. This pass grants no edit or merge authority.

## UI reviewer for UI-affecting changes

Assign the UI-reviewer role when the PR affects user-facing layout, controls, copy,
styling, assets or interaction behavior. For non-UI changes, omit this pass. If the
review is already being run as an authorized swarm, assign the UI slice to this
reviewer and merge its findings into the normal review output. Otherwise perform the
role within the existing review; this skill does not require extra agents or an
orchestration framework. Claim independent review only when it actually occurred.

At the pinned SHA, identify affected components and tasks, applicable UX/accessibility
requirements and the selected design/approved brand. Inspect rendered components and
exercise interactions when an authorized preview/browser is available, verifying that
the preview represents that revision. Check representative desktop and narrow mobile
viewports and relevant states such as loading, empty, error, populated, expanded and
keyboard focus. Record actual viewport dimensions and states inspected; choose only
states relevant to the change, not a repository-wide visual audit.

Use these principles in context, not as instructions to redesign unrelated surfaces:

1. **Recognizable, integrated controls.** Prefer recognizable icons over verbose labels
   for familiar actions, with accessible names and visible labels when ambiguity
   requires them. Consolidate redundant controls and use meaningful title hyperlinks
   where they serve the same navigation task. Preserve discoverability, semantics and
   keyboard/touch operation; do not make an unfamiliar action icon-only.
2. **Compact information density.** Reduce needless vertical padding, oversized
   headings/icons, multi-row controls and dividers. Preserve readable content, usable
   touch targets, visible focus and responsive reflow; compactness is not crowding.
3. **Self-explanatory public UX.** Remove redundant how-to prose, duplicated status
   text, meaningless labels and internal owner/developer bookkeeping from public
   surfaces. Preserve necessary errors, important state, disclosures and instructions
   genuinely needed to complete the task.
4. **Progressive disclosure.** Make primary content/actions obvious. Place secondary
   actions in appropriate overflow or on-demand controls and allow finished work to
   collapse where useful. Do not hide core tasks or make required state undiscoverable.
5. **Product-appropriate identity.** Prefer distinctive, content-appropriate visual
   identity; thematic motifs should reinforce meaning rather than add generic
   ornament. Assess the selected design, not an invented universal palette, font or
   theme. Personal aesthetic preference alone is not a defect.
6. **Meaningful interactions.** Where appropriate to the selected design, interactions
   and animation should be perceptible and useful. Preserve equivalent keyboard/touch
   use, reduced-motion and pause behavior where relevant, stable playback and useful
   content. Do not demand animation everywhere or add motion that obstructs tasks.
7. **Preserve approved design.** Keep approved logos, colors and assets, and unaffected
   design layers, unless the governing request authorizes changing them.

For each UI finding, include component, state and viewport, exact `path:line` or range,
observed evidence and user impact, the applicable requirement/principle and the simplest
correction. Separate rendered/interactive observations from source-based findings and
unverified hypotheses. If rendering, a relevant state or a viewport cannot be checked,
state the capability/coverage gap; never claim browser evidence not obtained.

Fold supported findings into **blocking** or **follow-up** alongside correctness and
complexity findings, without duplicating them. Material UX/accessibility defects or
explicit requirement violations can block under repository rules; aesthetic preferences
alone are not blanket blockers. The UI role grants no redesign, edit or merge authority
and does not replace existing correctness checks.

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
