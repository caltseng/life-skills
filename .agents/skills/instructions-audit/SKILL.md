---
name: instructions-audit
description: Audit AI agent instructions, skills, prompts and agent definitions (AGENTS.md, CLAUDE.md, .github/copilot-instructions.md and similar) for overconstraint, conflicts, duplication, obvious content, missing codebase gotchas and bloat. Use when reviewing or trimming agent guidance so current models get concise context and room for judgement.
---

# Instructions audit

Current models follow instructions closely, so excess or rigid guidance costs more
than it used to: it crowds out the task, collides with other sources and overrides
good judgement. Aim for the least guidance that reliably produces the right behavior.
Deletion is often the best fix.

## Scope

List the instruction sources in scope and when each loads: always-on files
(`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, nested or path-scoped
instruction files), skills, prompt files, agent definitions and tool descriptions.
Note which load together; conflicts and duplication matter most there. Read enough of
the code they describe to judge accuracy and what an agent could discover itself.

## Check

- **Rules where judgement suffices.** Absolute wording (never, always, must, capitals)
  on matters of taste or context. Rewrite as the goal plus the cue to judge by, such as
  "match the surrounding comment density" instead of "never write comments". Keep hard
  rules where a violation is unsafe, irreversible or breaks a real contract, and say why.
- **Conflicts.** Sources that direct different behavior in the same situation,
  including a skill contradicting always-on instructions. Pick one owner; fix the other.
- **Duplication.** The same guidance in several files or restated within one. Keep one
  canonical home and link to it.
- **Obvious or discoverable content.** Generic good practice, directory listings,
  versions, commands visible in scripts or CI, and descriptions of what code plainly
  does. Delete it.
- **Examples standing in for design.** Long worked examples or tool walkthroughs that
  compensate for an unclear interface. Prefer fixing the interface (enums, expressive
  parameter names, simple tool descriptions); keep an example only when a format is
  genuinely non-obvious.
- **Everything upfront.** Large always-on files or long skills carrying procedures
  needed only sometimes. Move them into skills or reference files loaded on demand,
  leaving a one-line pointer. For skills shared with Claude Code, prefer a pointer
  in `AGENTS.md` to read matching `.agents/skills/<name>/SKILL.md` files directly
  over maintaining a second copy. Check that Claude Code loads the pointer.
- **Memory and history.** Changelogs, past incidents, "previously" notes, session logs
  and personal preferences in shared instructions. Remove them or move them to the
  runtime's memory feature or project docs. Also flag instructions to publish
  research, review or verification stamps, verification-status disclaimers or
  method notes in user-facing output
  (see [UI copy](../pr-review/reviewers/ui.md#user-facing-copy)).
- **Missing gotchas.** Always-on files should spend most of their words on what an
  agent cannot infer: build or test quirks, generated files, surprising conventions,
  environment traps. Look for such traps in the code and recent fixes; report gaps that
  would make an agent fail.
- **Prose where a reference would serve.** Behavior described in paragraphs when a
  test, schema, type, script, mockup or rubric with a verifying check would be exact.
  Point to the reference, or propose one.
- **Verbosity.** Padding, repetition, motivational framing and sentences that change no
  behavior. Propose the shorter text.

Leave adjacent concerns to their own guides: locations, frontmatter and runtime-only
syntax to [runtime compatibility](../pr-review/reviewers/runtime-compat.md); drift
between docs and code to [documentation](../pr-review/reviewers/docs.md); needless
gates, approvals and waits that instructions impose to
[complexity-killer](../complexity-killer/SKILL.md).

## Report

Use the [shared finding format](../pr-review/reviewers/finding-format.md) with keys
prefixed `instructions-`. Make each fix concrete: quote the text and give the
replacement, the deletion or the destination it moves to. Favor findings that remove
real conflicts or many words over word-level nits. When trimming is substantial, give
the always-on size before and after.

Auditing does not authorize edits. Apply fixes only when asked, following the
repository's review and delivery rules.
