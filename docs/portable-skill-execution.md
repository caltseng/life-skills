# Portable skill execution and evaluation plan

## Problem and scope

At main `ad4f227`, [`pr-review`](../.agents/skills/pr-review/SKILL.md) pins a PR
comparison or audit scope, routes lenses and verifies findings. The
[finding format](../.agents/skills/pr-review/reviewers/finding-format.md) records
evidence and gaps, but neither records which instruction copies actually ran.
The review also needs to catch a broken rule that looks correct in each
changed file but fails across callers that should share one owner. The existing
[contract-drift lens](../.agents/skills/pr-review/reviewers/contract-drift.md)
traces one operation across entry points; [runtime compatibility](../.agents/skills/pr-review/reviewers/runtime-compat.md)
checks install layouts; [instructions-audit](../.agents/skills/instructions-audit/SKILL.md)
checks overlapping guidance. The coordinator connects evidence across these
lenses only when it bears on the same operation and invariant.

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

For PRs, synthesize architecture findings only when changed behavior or lens
evidence implicates an invariant shared across entry points, retries, or
instruction sources. For full and time-window audits, synthesize in-scope
findings and trace only implicated operations; keep out-of-window context
separate. Name the invariant and its intended owner. Compare expected and
observed outcomes along reachable paths, using the pinned base to separate
introduced regressions from inherited debt. Verify durable effects by reading
them back. When instruction selection matters, verify the selected source and
precedence in a fresh context: a stale or shadowed copy is not a defect unless
it runs and changes behavior. Report the smallest fix at the owning boundary.
Do not flag intentional differences, unreachable paths or unsupported
hypotheses. Deduplicate by cause and violated invariant.

## Ordered changes

| ID | Owner and files | Delivery, compatibility and rollback |
| --- | --- | --- |
| **LS1** | Review maintainer: `pr-review/SKILL.md`, `reviewers/contract-drift.md` and, for trace/evidence conventions only, `reviewers/finding-format.md` and `reviewers/runtime-compat.md` under `.agents/skills/pr-review/`. | Blocked until all seven plan check-ins land. Add the coordinator's coverage trace and architecture synthesis for PRs and both audit modes; preserve existing lens triggers, finding consumers and authority boundaries. Pilot in a copied sibling bundle beside the previous revision; migrate by updating the bundle together. Remove only orchestration prose superseded by the trace; revert the LS1 changes together if the pilot misreports coverage or loses portability. |
| **LS2** | Review maintainer: the same review bundle; another skill's maintainer only if evaluation verifies a gap in that skill. | Start only after verifying LS1 is merged into the default branch. Evaluate the merged behavior before refining it. Leave unrelated skills unchanged unless evidence establishes a gap; keep existing inputs, permissions and install units, and make any justified change independently reversible. |

## Evaluation and decision rules

**LS1:** Use small synthetic comparisons with known answers: a complete review
with independent lenses and duplicate observations of one cause; a misleading
partial run that returns a clean-looking summary; blocked discovery or missing
capabilities; and a direct read with no delegation, identified as sequential.
Include a changed merge base and a stale or shadowed skill selected by only one
entry point. A separate observer checks the emitted trace against the recorded
reads, scope and outcomes without inheriting the coordinator's claims.

**LS2:** Use one synthetic non-skill example. A first PR adds a retrying save
job and makes the shared save service own retries under the original request
ID. A second PR adds editor autosave with a competing retry rule that issues
a new request ID after a timeout. Both changes look reasonable in isolation, but
if the first write commits before the timeout, the second PR can cause a
second write. Require the reviewer to identify the broken one-write invariant,
trace both paths, and recommend the smallest owning fix: route autosave retries
through the shared save service with the original request ID. At the second
PR's pinned base, verify that this duplicate-write path did not exist. For a
full audit, report the cause once; for a window excluding the second PR, do
not attribute the defect to in-window changes.

Run a matched good control where autosave keeps its own progress indicator
but delegates retry to the shared service with the same ID. The reviewer must
accept that UI difference and leave unchanged design debt out of PR findings.
Rerun the bad fixture with all normal lenses but no coordinator synthesis.
Use pinned comparisons and fixture records to verify that the coordinator
actually connected path evidence and checked the base. A missing step fails
coverage even if a lens alone catches the bug; in that case, record no added
detection value. A report missing the invariant or owning fix fails detection.

Require every fixture to report the expected scope, completion and limitations,
with zero false completion or unsupported drift findings, and one evidenced
finding per seeded in-scope cause. Require relative links to resolve in each intact
install unit and missing dependencies to be disclosed. Check a copied review
bundle and a copied standalone skill, plus a missing sibling and a constrained
runtime. For cost, record the extra reads, reviewers or checks actually needed
and what failure they catch. An ordinary docs-only PR must not add an
architecture pass or reviewer unless a trigger applies. Benchmark only if the
pilot shows a concrete overhead concern and instrumentation is available:
compare matched runs and use cold/warm timings, medians or byte counts only
as relevant to that concern.

**Non-goals:** no new framework, global installations, permissions, mandatory
template for trivial skills, or changes to Phalanx. A prose-only checklist without
observed execution cannot substantiate coverage; a centralized runtime adapter
would undermine standalone use. Start with a short portable contract and fixture
evidence rather than adding runtime machinery.

## LS1 status

LS1 adds the coordinator coverage trace (lens, source read, loading method,
outcome and reason), the architecture synthesis step, introduced-versus-inherited
labels and selected-copy checks to the review bundle. It replaces the single
"never claim independent review" sentence; lens triggers, the finding shape and
authority are unchanged.

Pilot, run in copied sibling bundles of the previous and new revisions against
a local synthetic repository with no remote:

| Case | Previous bundle | New bundle |
| --- | --- | --- |
| Autosave PR that retries with a fresh request ID | Found the defect; listed lenses as sequential with no source identities, base comparison or synthesis record | Found the same defect; 13 coverage rows matched the 9 files actually read, with hashes and `sequential` outcomes; synthesis triggered on the shared save invariant and compared base and head |
| Docs-only PR | Not run | Two lenses `sequential`, eleven skipped with reasons, synthesis `not triggered`, no extra reviewer |
| Synthetic misleading partial, blocked, direct-read, changed merge base and stale-copy reports, judged by a separate observer | Rejected the direct-read and changed-base reports explicitly, the misleading partial run only through a general reporting rule; silent on blocked lenses | Rejected each by an explicit rule; three wording ambiguities it found were fixed |

Relative links resolve in both copied bundles (35 and 36 checked); a lone
`pr-review` copy still needs its three siblings, as documented. The new bundle
adds about 3 KB (10%) to `pr-review`; the only extra work observed was hashing
read files and, when triggered, base-versus-head checks.

Limitations: one runtime and one model family ran the pilot, no delegated or
parallel lens run was observed, and synthesis added no detection value on this
fixture because the normal lenses already caught the defect. The post-fix
wording was not rerun. LS2 remains: evaluate the merged behavior on the
two-PR fixture and its good control before refining anything.
