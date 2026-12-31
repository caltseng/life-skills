---
name: bug-bash
description: Run an LLM-driven exploratory bug bash on a product build. A coordinator derives product-specific user-goal charters, independent testers drive the real UI in a browser (or the real CLI, API or skill for non-UI tools) with synthetic data, and the coordinator reports reproduced findings with stable IDs and honest coverage for the requester to triage. Use for sanity checks, release smoke passes or "make sure it works" requests; not a scripted test suite or merge gate.
---

# Bug bash

Explore a pinned build the way users would, let what you observe choose the next
action, and report only what you actually exercised. One coordinator owns the scope,
charters, coverage and final report; testers explore. Keep the effort proportional:
a small tool may need one tester and three charters.

## 1. Pin the scope

Record before testing:

- **Build:** repository and commit SHA, or preview URL and version. Restart or
  relabel if it changes mid-bash.
- **Skill source:** the path of this file as read and how it was loaded (native
  discovery or direct read), with a revision or SHA-256 when observable.
- **Scope:** what is in and out, the environment (OS, browser, viewport sizes) and
  the time box.
- **Entry points:** discover the real ones from the README, routes, navigation,
  `--help`, API docs or skill frontmatter. Do not invent features.
- **Known issues:** list open issues, TODOs and documented limitations so findings
  can be deduplicated.

Default to an isolated local preview or build and synthetic data. Never mutate live
systems, sign in to real or sensitive accounts, use personal records, deploy, or
capture screenshots of private data. If only a live target exists, test read-only
flows and mark the rest blocked.

## 2. Write charters

Derive short user-goal charters specific to this product, each one sentence naming a
user, a goal and the evidence of success, for example "A new user creates a list,
adds two items, reloads and still sees both." Cover the main journeys first, then
edges that matter here: empty and invalid input, interruption (back, reload, closing
a dialog, double submit), recovery after an error, persistence, wide and narrow
layouts, keyboard-only use and confusing feedback. Skip what does not apply.

## 3. Explore

Give each tester the pinned scope, its charters, the known-issues list and this file.
Run testers as independent agents with clean state (fresh browser profile or private
window, fresh synthetic data, no shared notes) for distinct journeys when the runtime
supports it. Otherwise run charters one at a time, resetting state between them, and
record the fallback as `sequential`. Delegating or listing a charter is not
execution; record what actually ran.

Each tester:

1. Starts with the normal user flow for the charter.
2. After every action, observes the result (rendered page, screenshot, output, exit
   code), re-reading once the page settles so it is not stale, and chooses the next
   action from what it saw: probe what looked odd, interrupt, retry, go back or
   reload, try recovery. Do not follow a fixed script.
3. Stops when the charter's goal is met or blocked, or the time box ends.

Example: *observation* - after adding "Milk" the counter still reads "0 items";
*choice* - reload to tell a display bug from lost data; *outcome* - after reload the
item is gone too, so the add never persisted. Reproduce from a fresh state, then
record it as a failure.

### UI products: use a real browser

- Load the pinned build in a real browser and drive it through user-facing controls:
  click, type, select, keyboard navigation, back, forward and reload.
- Inspect rendered state and take screenshots, at a wide (about 1280 px) and a
  narrow (about 375 px) viewport when layout is in scope. Check visible focus, tab
  order, labels, clipping, overlap and whether feedback is understandable.
- Verify outcomes the user relies on: after reload or revisit, saved state is still
  there and correct.
- Browser automation may perform individual actions you chose after observing. It
  must not replace exploration with a prewritten playback, test suite, DOM or
  storage mutation, API-only calls or code reading; use those only for diagnosis.
  Clearing site data to reach a fresh state is setup, not testing.
- If no browser or no runnable build is available, the UI charters are `blocked`,
  not passed. Say what was missing.

### Non-UI tools

For a CLI, API, library or agent skill with no UI, interact with the real artifact
using synthetic inputs: run commands, call endpoints in a local sandbox, or invoke
the skill on a disposable example. Exercise help text, normal use, invalid input,
interruption and rerun. Label this coverage `non-browser`.

### Safety and cleanup

Use only synthetic data. Remove test accounts, files, servers and other resources the
bash created, and record anything that could not be cleaned up. Do not fix bugs
during the bash.

## 4. Confirm and record findings

- Reproduce each suspected failure from a fresh state. If it does not reproduce,
  report it as `unconfirmed` with what was tried.
- Separate observed failures from suggestions (usability or design ideas without a
  failure).
- Deduplicate against the known-issues list and other testers' findings; reference
  the existing issue instead of reporting a new bug.

Give each finding a stable ID (`BB-1`, `BB-2`, ...) that does not change between
report revisions, and record:

| Field | Content |
| --- | --- |
| ID and title | Stable ID and short symptom |
| Steps | Exact steps from a fresh state |
| Expected / actual | What a user would expect and what happened |
| Impact | Who is affected and how badly |
| Environment | Build, browser or runtime, viewport |
| Evidence | Screenshot for visual bugs, output or log excerpt with no private data, or an explicit gap |

## 5. Report

Report the pinned scope and skill source, how testers ran (`independent`,
`sequential` or `non-browser`), and one coverage row per charter:

| Charter | Tester | Mode | Outcome | Evidence or reason |
| --- | --- | --- | --- | --- |

Outcome is `passed`, `failed`, `blocked` or `untested`. A charter passes only if it
was exercised and the goal was met. Blocked or untested charters make coverage
incomplete; never report incomplete coverage as clean. Then list confirmed findings,
unconfirmed findings, suggestions, cleanup status and limitations.

## Handoff

The bash is report-only: deliver the report to the requester and stop. Confirming a
bug is not consent to file or fix it. The requester selects which finding IDs to act
on. Only selected findings are handed off, for example as issues or as fix intake to
a work queue such as Phalanx, and only by the requester's chosen route. Selection
happens before intake; fix instructions describe the bug, not the triage. Each selected
fix then follows that repository's normal delivery rules. The bash itself grants no
authority to edit, fix, file, merge or deploy.
