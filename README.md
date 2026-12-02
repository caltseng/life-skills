# Life skills

Reusable agent skills for evidence-based software maintenance:

- [complexity-killer](.agents/skills/complexity-killer/SKILL.md) finds unnecessary
  complexity and blockers without weakening necessary safeguards.
- [pr-review](.agents/skills/pr-review/SKILL.md) reviews an exact PR head for simplicity,
  reliability and correctness, including a focused complexity-killer pass. A review
  recommendation does not grant merge authority.

## Install and use

Copy both skill folders, including their `SKILL.md` files, into your repository's
skill directory:

| Agent | Repository directory |
| --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.github/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` |

Keep the folders as siblings so the relative skill link works. Use an agent version
that supports skills and follow its skill-loading and repository-trust requirements.
Ask it to "Use complexity-killer to audit this change" or "Use pr-review to review
this PR at its current head." Supply the change or PR and intended scope. Auditing
and reviewing alone do not authorize edits; local repository rules still apply.

Adapted from [caltseng/phalanx](https://github.com/caltseng/phalanx/tree/9c466a5dad496603a37eab64642e366181320c3b/.agents/skills)
at commit `9c466a5dad496603a37eab64642e366181320c3b`. The review skill is
repository-neutral; neither skill requires the source repository.
