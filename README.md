# Life skills

Reusable agent skills for evidence-based workflows:

- [complexity-killer](.agents/skills/complexity-killer/SKILL.md) finds unnecessary complexity and blockers.
- [performance-review](.agents/skills/performance-review/SKILL.md) traces workload costs and bottlenecks.
- [pr-review](.agents/skills/pr-review/SKILL.md) reviews an exact PR head or audits a repository or time window.
- [bug-bash](.agents/skills/bug-bash/SKILL.md) runs LLM-driven exploratory testing in a real browser or against a real CLI, API, library, or agent skill, and reports reproduced findings and coverage without fixing bugs.
- [instructions-audit](.agents/skills/instructions-audit/SKILL.md) trims and untangles agent instructions, skills and prompts.
- [expense-receipt-inventory](.agents/skills/expense-receipt-inventory/SKILL.md) builds itemized expense inventories from exports and receipts.
- [finance-reports](.agents/skills/finance-reports/SKILL.md) refreshes a private finance workbook from Monarch Money and can render private HTML summaries.
- [github-wrapped](.agents/skills/github-wrapped/SKILL.md) turns a username and year into an evidence-backed GitHub recap.
- [goodreads-export](.agents/skills/goodreads-export/SKILL.md) guides full Goodreads account downloads and library CSV backups.
- [country-prayer-sheet](.agents/skills/country-prayer-sheet/SKILL.md) researches Operation World and local Christian sources for specific church and mission prayers in a one-page PDF with landmark and people photos.
- [windows-android-emulator](.agents/skills/windows-android-emulator/SKILL.md) guides official Android emulator setup and troubleshooting on Windows.

## Install and use

To install skills in another repository or for personal use, copy the desired
skill folders, including their `SKILL.md` files, to one of these locations:

| Agent | Repository directory | Personal directory |
| --- | --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` | `~/.agents/skills/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.agents/skills/` | `~/.agents/skills/` where local personal skills are available |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |

This repository maintains one copy in `.agents/skills/`. Codex and Copilot
discover it there. For Claude Code, use the pointer in [AGENTS.md](AGENTS.md)
to read skills directly. If your setup does not load `AGENTS.md`, ask Claude
Code to read it explicitly rather than adding a second copy of the skills.

Install `pr-review`, `complexity-killer`, `performance-review` and `instructions-audit`
together as siblings so their relative links work. The other skills can be installed
independently.

### Check which review copy ran

A `pr-review` report identifies the coordinating `pr-review/SKILL.md` on its
**Coordinator source** line and lists each reviewer source in the lens coverage
trace. Both record how the source was loaded and its revision or SHA-256 when
observable. To confirm the copies you intended ran, compare each reported source
with the matching file in your intended install, for example by hashing both with
`sha256sum` or PowerShell `Get-FileHash`. Matching lens sources do not verify the
coordinator: check its source separately and treat an absent coordinator line or
one marked `identity unverified` as unverified. If a
repository and a personal directory both hold the skills, check each; the
agent's documentation above says which takes precedence. A lens source that does
not match, or a lens whose copy cannot be told, means coverage is incomplete; a
row that only lacks a hash or revision is a disclosed gap, not incomplete coverage.
To update an install, replace all four bundle folders together from one revision
of this repository rather than editing single files.

### Review lenses

[The review orchestrator](.agents/skills/pr-review/SKILL.md) lists the standalone lenses.

See the [portable skill execution and evaluation plan](docs/portable-skill-execution.md)
for the original design and pilot results; the review orchestrator above defines
the current procedure.

### Example prompts

- "Use complexity-killer to simplify this change without weakening safeguards."
- "Use performance-review to find bottlenecks in this workload."
- "Use pr-review to review this PR at its current head."
- "Use bug-bash on this app's local preview and report what you find." Without skill discovery: "Read .agents/skills/bug-bash/SKILL.md and follow it to bug-bash this app."
- "Use instructions-audit on this repository's AGENTS.md and skills."
- "Use expense-receipt-inventory with this export to inventory last year's vehicle repairs."
- "Use finance-reports to refresh my private workbook from this Monarch export and render an HTML summary."
- "Use github-wrapped for USERNAME for YEAR."
- "Use goodreads-export to download a copy of my Goodreads data."
- "Use country-prayer-sheet to make an A4 prayer sheet for Nepal, starting with Operation World and local church sources."
- "Use windows-android-emulator to troubleshoot boot on Windows."

## Attribution

The complexity-killer and original pr-review skills were adapted from
[caltseng/phalanx](https://github.com/caltseng/phalanx/tree/9c466a5dad496603a37eab64642e366181320c3b/.agents/skills)
at commit `9c466a5dad496603a37eab64642e366181320c3b`. All review skills are
repository-neutral.
