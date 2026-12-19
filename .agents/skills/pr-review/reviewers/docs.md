# Documentation reviewer

Keep READMEs, docs, agent instructions and code comments in the pinned scope
accurate, useful and short. The best fix is often deletion.

## Check

- **Drift.** Compare each documented command, path, setting, interface and behavior
  with the current code, scripts and configuration. Report statements that are wrong,
  stale or describe removed features, with the code location that contradicts them.
- **Gaps.** Things a user or contributor cannot learn from the code and needs to know:
  purpose, install and run steps, required configuration, trust or privacy limits, and
  non-obvious decisions. Report only gaps that would make someone fail or guess.
- **Delete what does not need documenting**, especially prose that duplicates code:
  - field, flag, endpoint, constant or test listings the code already defines;
  - walkthroughs of what the code does line by line;
  - history of finished work, changelogs inside guides, and "previously" notes;
  - the same policy repeated across several files instead of linked once;
  - research, review or verification stamps, verification-status disclaimers
    and extra dates in reader-facing docs
    (see [UI copy](ui.md#user-facing-copy)).
- **Quality.** Unclear or padded sentences, wrong audience, broken or absolute links
  where relative links work, and headings that do not match content.

For each finding, quote the exact text, give the code or doc it conflicts with, and
propose replacement text or deletion. Report in the
[shared finding format](finding-format.md).
