---
name: pr-review
description: Review a pull request at its exact head, or audit a repository or time window, by running independent reviewer lenses (correctness, contract drift, security, code quality, test quality, complexity, performance, docs, structure, AI runtime compatibility, agent instructions, port parity, UI) and merging their findings. Provides evidence-based findings without granting edit or merge authority.
---

# Review orchestrator

Pin a scope, choose lenses, run each lens independently, then merge and verify
their findings. Each lens lives in its own file so it can be handed alone to an
independent reviewer. One coordinator per repository owns the pinned scope, the
coverage trace and the final report.

## 1. Pin the scope

Read the governing request and repository instructions, such as `AGENTS.md`. Record
the path of this coordinating skill as actually read and its revision or SHA-256
when observable; otherwise write `identity unverified`. Include how it was
loaded: native discovery, explicit direct read, or `unverified` when you cannot
tell which copy ran. Record the review start in UTC for compatibility age checks,
then pin one of:

- **PR head.** Record the head SHA, actual target branch (do not assume `main`)
  and merge base (`git merge-base <target> <head>`). Review the head against that
  merge base. Before delivering, recheck all three. Restart if the head or merge
  base changed, including when the same head is retargeted to a different merge
  base. If only the target advanced or was renamed with the same merge base, the
  comparison is intact: update the recorded target and continue. If you cannot
  recheck, label the result snapshot-only with the pinned values.
- **Audit.** Record the repository revision and the window or paths, for example
  code changed in the last 7 days (`git log --since=7.days`). List the commits and
  files in scope.

## 2. Choose lenses

| Lens | Run when |
| --- | --- |
| [Correctness and reliability](reviewers/correctness.md) | Code or behavior changes |
| [Contract drift](reviewers/contract-drift.md) | An operation has several entry points (UI, API, CLI, jobs, retries) or the change touches one of them; audits |
| [Security](reviewers/security.md) | Code, config, dependencies, permissions or trust boundaries change where security can be affected; explicit security audits, even without a diff |
| [Code quality](reviewers/code-quality.md) | Code or tests change |
| [Test quality](reviewers/test-quality.md) | Tests or tested behavior change, or an explicitly requested audit includes test quality |
| [Complexity](../complexity-killer/SKILL.md) | New logic, state, gates, retries or abstractions; migration or compatibility behavior in PR touched or affected paths |
| [Performance](../performance-review/SKILL.md) | Changed paths affect latency, throughput or resources |
| [Documentation](reviewers/docs.md) | Docs change, or code changes something documented |
| [Structure and modularization](reviewers/structure.md) | Files are added, moved or grow large; audits |
| [AI runtime compatibility](reviewers/runtime-compat.md) | Agent instructions, skills or prompts change |
| [Agent instructions](../instructions-audit/SKILL.md) | Agent instructions, skills, prompts or agent definitions change |
| [Port and rewrite parity](reviewers/port-parity.md) | A replacement implementation exists |
| [UI](reviewers/ui.md) | User-facing strings (including published descriptions and metadata), layout, styling or interactions change |

Honor a caller's explicit lens list. Record each skipped lens and its one-line reason in
the coverage trace (step 3).
Keep test-quality review scoped to affected tests and behavior, not unrelated suites.
Keep security review scoped to affected assets and trust paths, expanding across files
only as needed to establish control, defenses and impact. Unrelated docs-only changes
can skip security with a reason; security-relevant instructions are not an automatic skip.

Use the [migration and compatibility check](../complexity-killer/SKILL.md#migration-and-compatibility)
within complexity review for PRs and within contract review for full and bounded
audits, even without new logic. Pass the pinned UTC start and linked guidance to
the lens doing the check. Include existing paths in full audits; for windowed or
path-bounded audits, report only in-scope paths and use earlier history for context,
not coverage. Use the existing lens coverage row and finding format; do not add a
separate reviewer, report or gate. Look up history only for in-scope candidates.

## 3. Run each lens independently

Give each lens reviewer the pinned scope, the governing request, its lens file and the
[shared finding format](reviewers/finding-format.md), and nothing from other lenses.
Run lenses as parallel independent agents when the runtime supports them; otherwise,
or when the caller or the runtime's governing instructions require a single reviewer,
run them one at a time, writing down each lens's findings before starting the next.
For actual vulnerability review, use an available specialized security-review agent
when the runtime's governing instructions require it. If unavailable, report the gap
and follow those instructions; do not silently substitute or claim specialist review.

Record one coverage row for every lens listed in step 2, including skipped ones:

| Lens | Source read | Loaded by | Outcome | Evidence or reason |
| --- | --- | --- | --- | --- |

- **Source read:** the lens or skill file actually read, with its revision or
  content hash when observable; otherwise write `identity unverified`.
- **Loaded by:** native discovery, explicit direct read, or `unverified` when you
  cannot tell which copy ran.
- **Outcome:** `independent` (a separate reviewer applied the lens to the pinned
  scope and returned its own scope line), `sequential` (you applied it yourself,
  including direct reads without delegation), `skipped` or `blocked`. Give a reason
  for every outcome other than `independent`.
- **Evidence:** the lens's scope line and finding keys, or `No supported findings`.

Delegating a lens, listing a skill or assuming it is installed is not execution.
Coverage is incomplete when an applicable lens was blocked, skipped without the
caller's exclusion, or you cannot tell which copy ran; a missing revision or hash
alone is disclosed but does not make coverage incomplete. An incomplete review is
never reported as clean.

## 4. Merge, synthesize and verify

- Merge findings with the same cause across lenses into one, keeping the strongest
  evidence and the highest supported priority.
- **Architecture synthesis.** For a PR, synthesize only when changed behavior or
  lens evidence implicates an invariant shared across entry points, retries or
  instruction sources; otherwise record `not triggered` with the reason. For an
  audit, synthesize in-scope findings and trace only implicated operations; keep
  out-of-window context separate. Name the invariant and its intended owner,
  compare expected and observed outcomes along reachable paths as in
  [contract drift](reviewers/contract-drift.md), and label each failure introduced
  or inherited against the pinned base (the merge base for a PR, the revision
  before the window for a window audit; for a full audit, only where history
  shows it). Verify durable effects by reading them back. When instruction
  selection matters, verify the selected source and precedence in a fresh
  context; a mismatch is a defect only if the selected source runs and changes
  behavior. Report the smallest fix at the owning boundary and
  mark these findings as coordinator synthesis, citing the lens evidence they
  connect. Do not flag intentional differences, unreachable paths or unsupported
  hypotheses.
- Deduplicate by cause and violated invariant. Spot-check every blocking finding,
  every synthesized finding and a sample of follow-ups against the pinned
  revision; drop or downgrade claims that do not hold.
- Report the pinned scope (and, for a PR, whether it was rechecked at delivery or
  is snapshot-only), one concise **Coordinator source** line with the recorded
  source identity alongside the lens coverage trace, whether coverage is
  complete, the synthesis outcome, merged findings in the shared format,
  unsupported suspicions, and checks run or not run. Say explicitly when there
  are no blocking findings.

## Authority

Review alone does not authorize edits, approvals or merges, or waive repository review and delivery rules.
