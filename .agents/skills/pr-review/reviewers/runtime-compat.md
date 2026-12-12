# AI runtime compatibility reviewer

Check that agent instructions, skills and prompts in the pinned scope work in any
agent runtime, especially GitHub Copilot and OpenAI Codex, not only the one that
wrote them.

## Check

- **Locations.** Skills live where each supported runtime looks for them, or the
  repository documents how to install them there. One copy in `.agents/skills/`
  serves both Codex and Copilot; don't require separate copies for them. Claude
  Code uses `.claude/skills/`; repository-wide guidance belongs in `AGENTS.md`.
  Verify against each runtime's current documentation rather than assuming.
- **Frontmatter.** Skill files use only fields every supported runtime accepts, such as
  `name` and `description`. Runtime-only keys, tool allowlists or model settings are
  findings unless the repository targets only that runtime.
- **Runtime-only syntax and terms.** Slash commands, named tools, built-in agent names,
  UI buttons or panels, `@` mentions and special link schemes that only one runtime
  understands. Replace them with plain instructions that describe the intent.
- **Links and paths.** Plain Markdown with relative links that resolve after install.
  No absolute local paths, and no links that break when a skill folder is copied alone.
- **Capability assumptions.** Instructions that require subagents, a browser, network
  access or a particular tool should say what to do when the runtime lacks it.

For each finding, name the runtime that would fail and how. Report in the
[shared finding format](finding-format.md).
