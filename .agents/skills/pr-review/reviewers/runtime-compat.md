# AI runtime compatibility reviewer

Check that agent instructions, skills and prompts in the pinned scope work in any
agent runtime, especially GitHub Copilot, OpenAI Codex and Claude Code, not only
the one that wrote them.

## Check

- **Locations.** Skills live where each supported runtime looks for them, or the
  repository documents how to install them there. One copy in `.agents/skills/`
  serves both Codex and Copilot; don't require separate copies for them. Claude
  Code discovers project skills in `.claude/skills/`; instead of duplicating
  shared skills there, add a pointer in `AGENTS.md` to read matching
  `.agents/skills/<name>/SKILL.md` files directly.
- **Instruction loading.** Check Claude Code's `CLAUDE.md`/`AGENTS.md`
  precedence in the target setup. In fallback mode, project `CLAUDE.md` takes
  precedence over `AGENTS.md`. If the setup loads `CLAUDE.md` and honors imports,
  import the root `AGENTS.md` from it (`@AGENTS.md` from the root `CLAUDE.md`,
  or `@../AGENTS.md` from `.claude/CLAUDE.md`). Verify that the pointer loads
  through the import or fallback; otherwise document an explicit read where
  permitted. Verify against each runtime's current documentation.
- **Frontmatter.** Skill files use only fields every supported runtime accepts, such as
  `name` and `description`. Runtime-only keys, tool allowlists or model settings are
  findings unless the repository targets only that runtime.
- **Runtime-only syntax and terms.** Slash commands, named tools, built-in agent names,
  UI buttons or panels, `@` mentions and special link schemes that only one runtime
  understands. Replace them with plain instructions that describe the intent.
- **Links and paths.** Use plain Markdown with relative links that resolve in the
  documented install unit. Treat each skill folder as standalone unless the
  install instructions say to copy a bundle of sibling folders together. In
  that case, preserve the sibling layout when checking links. Don't flag links
  that resolve in the bundle; report a required sibling or target that's
  missing from that layout. Flag absolute local paths in either case.
- **Capability assumptions.** Instructions that require subagents, a browser, network
  access or a particular tool should say what to do when the runtime lacks it.
- **Selected copy.** When several copies of a skill or instruction file exist,
  record which one each runtime actually loads and whether it was discovered
  natively or read directly; mark a runtime you could not check as unverified.
  A stale copy is a finding only when a runtime selects it and that changes
  behavior.

For each finding, name the runtime that would fail and how. Report in the
[shared finding format](finding-format.md).
