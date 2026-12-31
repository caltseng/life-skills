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

## LS2 status

LS2 ran the merged LS1 bundle (`fca8f31`) against the two-PR fixture: a local
synthetic Node repository with no remote, where PR 1 makes `SaveService` own
same-ID retries and PR 2 adds autosave with its own fresh-ID retry. A store
readback probe confirmed the seeded cause (two or three revisions for one
autosave; one for the good control; no autosave path at PR 2's base). Each case
ran in a separate session that read the copied bundle directly; the fixture
author graded the reports against the known answers.

| Case | Expected | Observed |
| --- | --- | --- |
| Bad PR 2 | Seeded cause once, invariant, owner, base check | Found once as coordinator synthesis naming `SaveService` and the one-write rule; the fix routes autosave retries through `SaveService.saveWithRetry` with one request ID and payload per logical save; manual, queued and autosave paths traced; absent at the merge base |
| Bad PR 2, synthesis step removed | Fails coverage | Same detection, no synthesis record, so it fails coverage; synthesis added no detection value here |
| Good control | Accept own progress UI; no seeded cause | Accepted the UI difference and the delegated retry; no seeded-cause finding |
| Full audit with PR 2 merged | Seeded cause once, attributed to PR 2 | Reported once and attributed to the autosave commit |
| Window covering only PR 1 | No autosave attribution | Autosave kept as out-of-window context; no autosave finding |
| Docs-only PR | No architecture pass or extra reviewer | Documentation lens applied, the rest skipped with reasons; synthesis `not triggered` |

Every report gave full revisions, per-lens hashes and direct-read loading, and
merged same-cause lens observations into one finding. The fixture also had two
real unseeded defects (a stale dirty flag after an edit during autosave, and a
queue flush that drops unattempted saves on failure). Every autosave review
mentioned the dirty flag; both audits reported the queue defect, and the window
audit attributed it to PR 1. Two good-control
and full-audit findings about overlapping autosave ticks reproduce at the method
level but depend on a scheduler the fixture lacks; reviewers listed that
limitation, so no rule change was made for it.

Cost: synthesis added no reviewer. It added one entry-point table covering the
manual, queued and autosave paths, a read of the shared `SaveService` and `Store`,
and a merge-base check. Its only verified detection came from an isolated store
readback, which the ablation run also performed. On this fixture, the extra
steps caught no failure that the lenses missed, as the ablation shows. They are
the only record that proves the cross-path invariant and the base were checked,
so a lens-only report fails coverage. No timing or byte counts were measured,
because no overhead concern arose.

All six runs reported `sequential` lenses with an improvised "fits one direct
read" reason. The skill allowed sequential runs only when the runtime lacked
independent agents; a likely driver is the runtime's own guidance to handle small
reviews directly, though no report cited it. `pr-review` now also allows one reviewer when the caller or
runtime instructions require it. Two reruns of the bad PR then tested asking each
sequential row to name its reason (first in prose, then as fixed labels that
excluded scope size). Both still cited a compact scope, so that wording was
dropped. Both reruns kept the same detection, synthesis and base check. The
README now explains how to confirm which copy ran, detect a second copy, and
update the bundle together.

Install units: the four-folder review bundle resolved all 36 relative links in a
copied `.agents/skills/` layout; each standalone skill resolved its own links. A
lone `pr-review` copy left exactly its three sibling links unresolved, and a bundle
without `complexity-killer` left its two dependent links unresolved, matching the
README's install guidance.
No other skill showed a gap that this contract closes, so none changed.

Limitations: one runtime and model family ran every case; subagent delegation
returned no output in the coordinating runtime, so no `independent` lens outcome
was observed; reports were graded by the fixture author rather than a separate
observer. The intake's chart-state and intentional-adapter fixtures are outside
this plan and were not run. Remaining work: observe an `independent` lens run
in a runtime with working delegation, and find a way to get truthful
`sequential` reasons that observed runs actually follow.

## Migration and compatibility pilot

A fresh reviewer used explicit direct reads from a copied sibling bundle
(`pr-review` SHA-256 prefix `62e1a07ef5db`, `complexity-killer` `9e04ba05ede2`,
and `contract-drift` `4e02e37d2e02`). The synthetic comparisons shared a pinned
start of `2026-12-31T00:00:00Z`. The PR head and audit snapshot were `8e66e64`;
the PR target and merge base were `7a359fc`, unchanged when rechecked.

| Comparison | Existing lens used | Observed finding |
| --- | --- | --- |
| PR touching the command and reader tables | Complexity | Remove only the inherited eight-day `alpha` alias; its recent rename did not reset its age |
| Full audit | Contract drift | Same removal, including behavior that predates the audit window |
| Audit window starting Dec 30, 00:00 UTC | Contract drift | Same inherited finding on the in-window command table; earlier commits established age, not coverage |
| Same window limited to `saved.txt` | Contract drift | No removal finding; out-of-scope aliases were not counted |

The reviewer retained the retired `beta` and `gamma` aliases (exactly 168 and
144 hours old), the older reader still required for saved v1 data and recovery,
and a URL mapping with neither verified default-branch landing nor support
evidence. Each run was sequential and limited to the compatibility check; the
pilot explicitly excluded other lenses. Bundle-relative links and anchors
resolved. The fixture tested review decisions, not runtime behavior or native
skill discovery.
