# Structure and modularization reviewer

Check that the repository's layout and module boundaries in the pinned scope make
the code easy to find, change and test. Judge against the repository's existing
conventions, not an imported ideal layout.

## Check

- **God files and modules.** Files that own several unrelated responsibilities or keep
  growing with every change. Propose a split along a real seam, not by line count.
- **Dependency direction.** Lower layers importing higher ones, core logic depending on
  a UI, transport or CLI layer, and import cycles. Name the dependency to invert or move.
- **Misplaced files.** Code, tests, scripts or docs in a directory whose purpose they do
  not match, and names that hide what a file contains.
- **Dead files.** Files, modules or assets with no reachable caller, build entry, test
  or documented consumer. Check indirect entry points and public consumers before
  calling something dead, and state remaining uncertainty.
- **Duplicated helpers.** Near-identical utilities in several places. Name the single
  home that callers should share.
- **Over-fragmentation.** Tiny modules or layers that exist only to forward calls. Merging
  is a valid fix.

Propose the smallest move, merge or split that fixes each problem and list the files
and imports it touches. Report in the [shared finding format](finding-format.md).
