# Portable skill execution and evaluation plan

## Problem and scope

At main `ad4f227`, [`pr-review`](../.agents/skills/pr-review/SKILL.md) pins a PR
comparison or audit scope, routes lenses and verifies findings. The
[finding format](../.agents/skills/pr-review/reviewers/finding-format.md) records
evidence and gaps, but neither records which instruction copies actually ran
or lets a fresh observer distinguish completed work from a plausible summary
of assigned work. A standalone lens can correctly report its own files and
still miss a recurring failure at the boundary between callers, instruction
resolution and result reporting. The existing
[contract-drift lens](../.agents/skills/pr-review/reviewers/contract-drift.md)
traces one operation across entry points; [runtime compatibility](../.agents/skills/pr-review/reviewers/runtime-compat.md)
checks install layouts; [instructions-audit](../.agents/skills/instructions-audit/SKILL.md)
checks overlapping guidance. Local success in any one of those checks does
not show that two entry points loaded the same instructions or enforced the
same outcome. A coordinator must connect those observations, not infer a
common cause from similar symptoms.

Reuse what landed: [#16](https://github.com/caltseng/life-skills/pull/16)
owns the instruction audit, [#24](https://github.com/caltseng/life-skills/pull/24)
documents discovery/direct reads, [#27](https://github.com/caltseng/life-skills/pull/27)
owns finding shape, [#32](https://github.com/caltseng/life-skills/pull/32)
owns operation tracing, [#34](https://github.com/caltseng/life-skills/pull/34)
checks links in the documented install layout, and
[#35](https://github.com/caltseng/life-skills/pull/35) rechecks the PR comparison.
Replacement slices for those changes are superseded. Keep the landed
[Wrapped](https://github.com/caltseng/life-skills/pull/33) and
[Android](https://github.com/caltseng/life-skills/pull/36) fixes, open prayer-sheet
[#37](https://github.com/caltseng/life-skills/pull/37) and merged expense
[#38](https://github.com/caltseng/life-skills/pull/38) separate. Before each
implementation PR, refresh main, applicable audit findings and open PRs;
credit work that landed and fold genuine overlap into the owning slice
rather than filing duplicate items. No portfolio audit is part of this plan.

## Target contract

A substantial skill defines only the inputs, preconditions, procedure,
evidence, completion rule and truthful fallback needed for its outcome.
The caller owns authority and scope; the runtime owns discovery, permissions
and available capabilities; the skill owns procedure and completion claims.
Keep [documented install units](../README.md#install-and-use) intact: the four
linked review skills are a sibling bundle, and other folders stay independently
installable. Do not depend on repo-root docs or global copies at execution time.

For review, one coordinator per repository owns the pinned head, target and
merge base (or pinned audit revision plus explicit window/paths and commit
scope). Record, per applicable lens, the actual skill or file read and its
revision or content identity when observable, evidence locators, and outcome:
independently executed, sequential fallback, skipped or blocked, with reasons
for every non-independent outcome. Record native discovery versus explicit
direct read; if origin or freshness cannot be verified, say so. Do not count
delegation, metadata, or an assumed install as execution. Reuse the existing
finding shape; verify blockers and sample follow-ups against the pinned source,
collapse same-cause findings and disclose unchecked coverage. Report
snapshot-only or restart on comparison changes as the existing rule requires;
incomplete coverage is never an unqualified clean review.

For PRs, trigger architecture-drift synthesis when a change touches an entry
point, instruction resolution, or a shared behavior boundary, or when evidence
suggests a related recurrence. For full or time-window audits, always do a
bounded synthesis across in-scope findings and changes; trace only implicated
operations, keeping out-of-window context separate from audited coverage.
Start with the operation and its invariant, then map **actual** entry points
from configured calls and reachable code (for example native invocation,
direct reads, CLI/UI adapters and retry/resume where present). Compare the
expected and observed outcome, instruction source/precedence and durable
result per path. Check repository-local shadowing and stale installed copies
when multiple sources exist; neither a duplicate name nor an older copy is a
defect absent evidence that it is selected and changes behavior. Distinguish
intentional differences, unreachable paths and hypotheses from supported
findings. Use a fresh process or run context to verify selection and a fresh
read of the comparison or persisted result to verify effects, not the
originating actor's summary. Deduplicate by causal boundary and violated
invariant; keep distinct causes separate even when they look alike.

## Ordered changes

| ID | Owner and files | Delivery, compatibility and rollback |
| --- | --- | --- |
| **LS1** | Review maintainer: `pr-review/SKILL.md`, `reviewers/contract-drift.md` and, for trace/evidence conventions only, `reviewers/finding-format.md` and `reviewers/runtime-compat.md` under `.agents/skills/pr-review/`. | Blocked until all seven plan check-ins land. Add the coordinator's coverage trace and architecture synthesis for PRs and both audit modes; preserve existing lens triggers, finding consumers and authority boundaries. Pilot in a copied sibling bundle beside the previous revision; migrate by updating the bundle together. Remove only orchestration prose superseded by the trace; revert the LS1 changes together if the pilot misreports coverage or loses portability. |
| **LS2** | Skill maintainers: the same review bundle for evaluation-driven refinements, then representative substantial `SKILL.md` files such as [expense inventory](../.agents/skills/expense-receipt-inventory/SKILL.md) and [Goodreads export](../.agents/skills/goodreads-export/SKILL.md); install docs only if an install instruction changes. | Blocked on accepted LS1. Evaluate drift synthesis in realistic synthetic PR, full-audit and windowed-audit cases before adopting the contract in remaining substantial skills with a demonstrated gap. Keep existing inputs, permission boundaries and install units. Migrate one install unit per reviewable change; remove repeated guidance only once its canonical home is reachable in that unit. Revert an affected unit independently, without rolling back LS1. Leave simple or already adequate skills alone. |

## Evaluation and decision rules

**LS1:** Use small synthetic comparisons with known answers: a complete review
with independent lenses and duplicate observations of one cause; a misleading
partial run that returns a clean-looking summary; blocked discovery or missing
capabilities; and a direct read with no delegation, identified as sequential.
Include a changed merge base and a stale or shadowed skill selected by only one
entry point. A separate observer checks the emitted trace against the recorded
reads, scope and outcomes without inheriting the coordinator's claims.

**LS2:** Use fixtures where individually passing file checks conceal a recurring
cross-path failure, plus matched controls with intentional divergence, an unused
stale copy and similar symptoms from unrelated causes. A fresh evaluator compares
the PR, full audit and windowed audit reports with the fixture's expected paths,
causes and time bounds. Test copied standalone and bundled installs, including a
missing sibling and constrained runtimes. Use fake exports and permissions:
metadata-only receipts are not read receipts; a pending archive request or
library CSV is not a complete account export. Verify reported state by separately
reading fixture records, not by trusting task output. No live accounts or devices.

Require every fixture to report the expected scope, completion and limitations,
with zero false completion or unsupported drift findings, and one evidenced
finding per seeded in-scope cause. Require relative links to resolve in each intact
install unit and missing dependencies to be disclosed. No measured runtime
baseline is available here. Before LS1 changes, capture wall time, instruction
bytes read, reads/delegations and verification calls on the current bundle.
Repeat paired runs on the same fixtures, runtime/configuration and permissions
(compare cold and warm starts separately); report medians, spread and counts.
An ordinary docs-only PR must not add an architecture pass or extra reviewer
unless a trigger applies. If targeted synthesis adds cost, report it alongside
the missed failures it catches; trim redundant reads before broadening rollout.

**Non-goals:** no new framework, global installations, permissions, mandatory
template for trivial skills, or changes to Phalanx. A prose-only checklist without
observed execution cannot substantiate coverage; a centralized runtime adapter
would undermine standalone use. Start with a short portable contract and fixture
evidence rather than adding runtime machinery. This check-in changes only docs
and does not modify or execute skills.
