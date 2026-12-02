# Life skills

Reusable agent skills for evidence-based workflows:

- [complexity-killer](.agents/skills/complexity-killer/SKILL.md) finds unnecessary
  complexity and blockers without weakening necessary safeguards.
- [pr-review](.agents/skills/pr-review/SKILL.md) reviews an exact PR head for simplicity,
  reliability and correctness, with a complexity-killer pass and a scoped UI reviewer
  for UI-affecting changes. A review recommendation does not grant merge authority.
- [expense-receipt-inventory](.agents/skills/expense-receipt-inventory/SKILL.md) builds
  itemized expense/work inventories from Monarch or other exports and authorized
  Gmail, Google Photos or supplied receipts, for home projects, vehicle repairs and more.

## Install and use

Copy the desired skill folders, including their `SKILL.md` files, into your
repository's skill directory:

| Agent | Repository directory |
| --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.github/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` |

Install `pr-review` with `complexity-killer` as siblings so its relative link works.
The expense inventory skill is standalone. Use an agent version
that supports skills and follow its skill-loading and repository-trust requirements.
Ask it to "Use complexity-killer to audit this change" or "Use pr-review to review
this PR at its current head." Supply the change or PR and intended scope. Auditing
and reviewing alone do not authorize edits; local repository rules still apply.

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

The two review skills were adapted from [caltseng/phalanx](https://github.com/caltseng/phalanx/tree/9c466a5dad496603a37eab64642e366181320c3b/.agents/skills)
at commit `9c466a5dad496603a37eab64642e366181320c3b`. The review skill is
repository-neutral; neither skill requires the source repository.
