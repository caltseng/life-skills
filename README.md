# Life skills

Reusable agent skills for evidence-based workflows:

- [complexity-killer](.agents/skills/complexity-killer/SKILL.md) finds unnecessary
  complexity and blockers without weakening necessary safeguards.
- [performance-review](.agents/skills/performance-review/SKILL.md) traces real workloads
  and aggregate costs, distinguishing measurements, proven repeated work and hypotheses.
- [pr-review](.agents/skills/pr-review/SKILL.md) reviews an exact PR head or audits a
  repository or time window. It picks independent reviewer lenses, runs each alone and
  merges their findings. Review grants no edit or merge authority.
- [expense-receipt-inventory](.agents/skills/expense-receipt-inventory/SKILL.md) builds
  itemized expense/work inventories from Monarch or other exports and authorized
  Gmail, Google Photos or supplied receipts, for home projects, vehicle repairs and more.
- [github-wrapped](.agents/skills/github-wrapped/SKILL.md) turns a username and year
  into a fun, evidence-backed GitHub recap with activity trends, top projects, linked
  highlights and explicit counting, privacy and coverage limits.
- [windows-android-emulator](.agents/skills/windows-android-emulator/SKILL.md)
  documents official Windows emulator setup, boot readiness, keyboard/window
  troubleshooting and authorized mobile-app exploration boundaries.

## Install and use

Copy the desired skill folders, including their `SKILL.md` files, into your
repository's skill directory:

| Agent | Repository directory |
| --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.github/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` |

Install `pr-review` with `complexity-killer` and `performance-review` as siblings so
its relative links work. The complexity, performance, expense inventory, GitHub
Wrapped and Windows Android emulator skills are standalone. Use an agent version
that supports skills and follow its skill-loading and repository-trust requirements.

### Review lenses

`pr-review/SKILL.md` is the orchestrator. Each lens is a self-contained plain
Markdown instruction that one reviewer can run without reading the others; all
report in [one finding format](.agents/skills/pr-review/reviewers/finding-format.md).

```text
.agents/skills/
  complexity-killer/SKILL.md      complexity lens (also a standalone skill)
  performance-review/SKILL.md     performance lens (also a standalone skill)
  pr-review/
    SKILL.md                      orchestrator: scope, lens choice, merge
    reviewers/
      finding-format.md           shared finding format
      correctness.md              correctness and reliability
      security.md                 adversarial trust paths and vulnerability evidence
      code-quality.md             simplicity, reuse, duplication, verbosity
      test-quality.md             behavioral value, test anti-patterns, flaky-test risks
      docs.md                     doc drift, gaps and deletions
      structure.md                layout, god files, dependency direction
      runtime-compat.md           skills and instructions portable across runtimes
      port-parity.md              replacement implementation parity
      ui.md                       rendered UI and interaction review
```

Ask "Use pr-review to review this PR at its current head" or "Use pr-review to audit
code changed in the last 7 days." Name lenses to limit the run, or hand a single lens
file and the finding format to any agent. For a single standalone audit, ask "Use
complexity-killer (or performance-review) on this change." Runtimes with subagents run
lenses in parallel; others run them in sequence. Reviewing alone does not authorize
edits; local repository rules still apply.

The [test-quality lens](.agents/skills/pr-review/reviewers/test-quality.md) runs when
tests or tested behavior change, or an explicitly requested audit includes test quality.
It recommends keeping only tests with identifiable behavioral or invariant value,
checks false-confidence anti-patterns and specific flaky-test risks, and distinguishes
legitimate constant/version contracts from tests that merely repeat values. It scopes
review to affected tests, not unrelated suites, and grants no test-deletion authority.

The [security lens](.agents/skills/pr-review/reviewers/security.md) runs for
security-affecting code, config, dependency, permission and trust-boundary changes.
Ask "Use pr-review for a security audit of these paths at this revision" for an audit
without a diff. It traces attacker control to concrete impact, distinguishes proven
issues, supported risks and coverage gaps, and checks dependency advisories against
actual exposure. Unrelated docs-only changes may skip it with a reason. Validation is
read-only/safe by default; live probes and vulnerability publication need explicit
authorization, and reports never include secret values. Use a specialized security
reviewer when required by the runtime; report unavailable capabilities rather than
claiming review that did not happen. No findings is not a guarantee of security.

For expense work, ask "Use expense-receipt-inventory with this export to inventory
vehicle repairs for the specified year." Confirm scope, accounts and a big-ticket
threshold when running it. Gmail/Photos access depends on actual authorized tools;
Photos may require user-selected images or an export. Keep private records and
inventory outputs outside Git and public artifacts. Installing the skill grants no
account access.

For an annual recap, ask "Use github-wrapped for USERNAME for YEAR." Omit those
values to use the authenticated user and current year-to-date with an explicit
cutoff. The skill reuses authorized `gh` access, collects read-only evidence and
distinguishes profile contributions from timestamped PR, issue and review activity.
Private details require appropriate scope; reports are private by default and
publication requires separate authorization. Installing the skill does not run a
report or grant account access.

For emulator setup, ask "Use windows-android-emulator to set up or troubleshoot
an official Android emulator on Windows." The skill checks existing installations
before adding tools and separates boot/configuration evidence from successful app
use or data export. Installation, license acceptance, system changes and account
access still require their applicable authorization; reading the skill runs nothing.

The complexity-killer and original pr-review skills were adapted from
[caltseng/phalanx](https://github.com/caltseng/phalanx/tree/9c466a5dad496603a37eab64642e366181320c3b/.agents/skills)
at commit `9c466a5dad496603a37eab64642e366181320c3b`. All review skills are
repository-neutral; historical performance examples are illustrations, not dependencies.
