# Shared finding format

Every review lens reports in this format so an orchestrator can merge duplicates
and a caller can file each finding in any tracker without rewriting it.

Start with one scope line: the lens, the pinned revision or time window, the paths
reviewed and any evidence gaps (checks not run, states not rendered, paths not traced).

Then list findings, most consequential first. Combine findings with the same cause.
For each finding:

```markdown
### <key>: <title>

- Priority: blocking | follow-up
- Evidence: `path:line` (or range) at the pinned revision, with the observed
  behavior or concrete failure scenario and the rule, contract or requirement it
  violates. Label anything not observed as a reachable scenario or hypothesis.
  For a PR, say whether the head introduced the failure or the base already had
  it. A coordinator-synthesized finding says so and cites the lens findings it
  connects.
- Fix: the simplest correction, naming behavior preserved and behavior removed.
- Acceptance criteria: the observable result or focused check that proves the fix.
```

- **key** is a short stable slug of the lens and cause, such as
  `docs-stale-install-table`, so duplicate findings from different lenses can be
  matched.
- **blocking** means a supported defect, requirement violation or material risk under
  the adopting repository's rules. Everything else actionable is **follow-up**.
  Follow the repository's own severity scale when it has one.
- Skip style nits and tiny edge cases with no realistic impact.

End with **Unsupported suspicions** (kept separate, never mixed into findings) and,
when nothing is supported, the explicit line `No supported findings.`
