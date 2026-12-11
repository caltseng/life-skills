# Life skills

Reusable agent skills for evidence-based workflows:

- [complexity-killer](.agents/skills/complexity-killer/SKILL.md) finds unnecessary
  complexity and blockers without weakening necessary safeguards.
- [performance-review](.agents/skills/performance-review/SKILL.md) traces real workloads
  and aggregate costs, distinguishing measurements, proven repeated work and hypotheses.
- [pr-review](.agents/skills/pr-review/SKILL.md) reviews an exact PR head for simplicity,
  reliability, correctness and performance, applying complexity-killer and, when
  relevant, performance-review and a scoped UI reviewer. Review grants no merge authority.
- [expense-receipt-inventory](.agents/skills/expense-receipt-inventory/SKILL.md) builds
  itemized expense/work inventories from Monarch or other exports and authorized
  Gmail, Google Photos or supplied receipts, for home projects, vehicle repairs and more.
- [github-wrapped](.agents/skills/github-wrapped/SKILL.md) turns a username and year
  into a fun, evidence-backed GitHub recap with activity trends, top projects, linked
  highlights and explicit counting, privacy and coverage limits.

## Install and use

Copy the desired skill folders, including their `SKILL.md` files, into your
repository's skill directory:

| Agent | Repository directory |
| --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.github/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` |

Install `pr-review` with `complexity-killer` and `performance-review` as siblings so
its relative links work. The performance, expense inventory and GitHub Wrapped skills
are standalone.
Use an agent version that supports skills and follow its skill-loading and
repository-trust requirements.
Ask it to "Use complexity-killer to audit this change" or "Use pr-review to review
this PR at its current head." Supply the change or PR and intended scope. Auditing
and reviewing alone do not authorize edits; local repository rules still apply.
For a focused performance audit, ask "Use performance-review on this change."

The UI reviewer checks controls, density, clarity, progressive disclosure, visual
identity, interactions and approved-design preservation. It records actual rendered
coverage or gaps and joins an existing swarm only when one is already authorized;
non-UI reviews need no extra reviewer.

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

The complexity-killer and original pr-review skills were adapted from
[caltseng/phalanx](https://github.com/caltseng/phalanx/tree/9c466a5dad496603a37eab64642e366181320c3b/.agents/skills)
at commit `9c466a5dad496603a37eab64642e366181320c3b`. All review skills are
repository-neutral; historical performance examples are illustrations, not dependencies.
