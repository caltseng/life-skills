---
name: pr-review
description: Review a pull request at its exact head, or audit a repository or time window, by running independent reviewer lenses (correctness, contract drift, security, code quality, test quality, complexity, performance, docs, structure, AI runtime compatibility, agent instructions, port parity, UI) and merging their findings. Provides evidence-based findings without granting edit or merge authority.
---

# Review orchestrator

Pin a scope, choose lenses, run each lens independently, then merge and verify
their findings. Each lens lives in its own file so it can be handed alone to an
independent reviewer.

## 1. Pin the scope

Read the governing request and repository instructions, such as `AGENTS.md`. Then
pin one of:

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
| [Complexity](../complexity-killer/SKILL.md) | New logic, state, gates, retries or abstractions |
| [Performance](../performance-review/SKILL.md) | Changed paths affect latency, throughput or resources |
| [Documentation](reviewers/docs.md) | Docs change, or code changes something documented |
| [Structure and modularization](reviewers/structure.md) | Files are added, moved or grow large; audits |
| [AI runtime compatibility](reviewers/runtime-compat.md) | Agent instructions, skills or prompts change |
| [Agent instructions](../instructions-audit/SKILL.md) | Agent instructions, skills, prompts or agent definitions change |
| [Port and rewrite parity](reviewers/port-parity.md) | A replacement implementation exists |
| [UI](reviewers/ui.md) | User-facing strings (including published descriptions and metadata), layout, styling or interactions change |

Honor a caller's explicit lens list. Record each skipped lens with a one-line reason.
Keep test-quality review scoped to affected tests and behavior, not unrelated suites.
Keep security review scoped to affected assets and trust paths, expanding across files
only as needed to establish control, defenses and impact. Unrelated docs-only changes
can skip security with a reason; security-relevant instructions are not an automatic skip.

## 3. Run each lens independently

Give each lens reviewer the pinned scope, the governing request, its lens file and the
[shared finding format](reviewers/finding-format.md), and nothing from other lenses.
Run lenses as parallel independent agents when the runtime supports them; otherwise
run them one at a time, writing down each lens's findings before starting the next.
Never claim independent review that did not happen.
For actual vulnerability review, use an available specialized security-review agent
when the runtime's governing instructions require it. If unavailable, report the gap
and follow those instructions; do not silently substitute or claim specialist review.

## 4. Merge and verify

- Merge findings with the same cause across lenses into one, keeping the strongest
  evidence and the highest supported priority.
- Spot-check every blocking finding and a sample of follow-ups against the pinned
  revision; drop or downgrade claims that do not hold.
- Report the pinned scope (and, for a PR, whether it was rechecked at delivery or
  is snapshot-only), lenses run and skipped, merged findings in the shared
  format, unsupported suspicions, and checks run or not run. Say explicitly when
  there are no blocking findings.

## Authority

Review alone does not authorize edits, approvals or merges, or waive repository review and delivery rules.
