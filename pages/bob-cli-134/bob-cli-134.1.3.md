# Bead: bob-cli-134.1.3 — In this capture section and link warnings on Mac

[Bead Pages](../README.md) / [bob-cli-134.1](bob-cli-134.1.md) / bob-cli-134.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.md) · **Assignee:** `bob-cli-134.1.3` · **Size:** medium
**Created:** 2026-12-22 12:12:29 EST · **Closed:** 2026-12-23 02:31:30 EST
**Plan:** [202612/draft\_task\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/draft_task_links.md)

## Description

mac-picker: request draft rows for (( in Bob Mac Capture and render them as the In this capture section, with link-shaped locators, position badges, a single-undo splice, batch preview warnings, real-bob fixtures, docs, and a green macOS CI run.

## Notes

[2026-12-22T20:17:40Z · bob-cli-134.1.3] Local work is done; macOS CI has not run yet. Uncommitted in linked repo bob-mac-capture on base e1c70167.
Checks on the final tree: swift format lint exit 0; full swift test 3,794 tests, exit 0; just docs-check and just check-scripts pass; release bundle and typecheck-tests pass on a Mac scratch copy (since deleted). Hosted tests are type-checked only until CI runs them.
Mac latency (8 GB M1, release builds, real panel model with no window, synthetic 2,345-note vault with 668 open rows; 2 runs each of old app + bob 5d634999, then new app + bob 453140b9), p95 before -> after:
- picker open: 97.5-128.2 -> 89.7-95.0 ms (budget 100)
- local filter: 9.9 -> 9.8-10.0 ms (budget 16)
- settled preview: 20.7-22.9 -> 20.4-22.4 ms (budget 150)
- capture-perf-report on the same runs: preview-settled 21.4 -> 21.7 ms, picker-index 38.7 -> 38.6 ms
- payload -O 263,510 bytes; with -D 264,827 bytes for 3 draft rows
Not measured: on-screen paint. In a 1,303-row stress vault both old and new miss picker open (187 -> 155 ms) and local filter (26 -> 26 ms).
The harness wrote signposts to the Mac log on 2026-12-22 between about 15:05 and 15:35 EST, so capture-perf-report --last windows covering that time mix them in.

[2026-12-22T20:17:46Z · bob-cli-134.1.3] PROPOSED FOLLOW-UP: Picking a vault task with the caret inside a (( token leaves the rest of the token behind — in Bob Mac Capture on base e1c70167, `Plan @sase_bob ((cab|les)) then ship` becomes `[[sase_bob#^cables]]les)) then ship`. presentPicker clamps the mounted range at the caret; draft picks now use the full marker range from Bob, vault picks still do not.

[2026-12-22T20:17:51Z · bob-cli-134.1.3] PROPOSED FOLLOW-UP: Vault (( picks that carry cursor_after may skip native Undo — acceptPickerRow sends them to setPlainDraft instead of the text-view edit. Read from the code on base e1c70167, not reproduced.

[2026-12-22T20:17:56Z · bob-cli-134.1.3] PROPOSED FOLLOW-UP: MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration is flaky in the parallel suite — failed once at MeetingNotesSessionTests.swift:389, then passed 5 of 5 alone and in the next full run; untouched by this phase. Open bead bob-cli-qk tracks a sibling test in the same file, and closed bob-cli-ur.4 noted this one.

[2026-12-22T21:06:54Z · bob-cli-134.1.3--1] macOS CI has still not run on this work. Run 51159960634 (snapshot 7b49a98a, tree 6fce6007, identical to the uncommitted files) stayed queued from 20:19 UTC on 2026-12-22 with no macOS runner; the check stopped at 20:54 UTC on an API rate limit and could not cancel it. It is still queued, so a monitor now waits on that run instead of pushing a second one. Nothing in the code changed this turn. origin/master is still e1c70167.

[2026-12-22T21:06:59Z · bob-cli-134.1.3--1] PROPOSED FOLLOW-UP: Scripts/macos-ci-check in bob-mac-capture treats a GitHub API rate limit as an auth failure — an HTTP 403 "API rate limit exceeded" ends the check with "gh is not authenticated ... run gh auth login" (seen 2026-12-22 20:54 UTC) instead of waiting for X-RateLimit-Reset. The same error then blocks the cancel step, which leaves a queued run with a deleted branch holding a place in the macOS queue. The 10 s default poll also uses the 5,000 calls/hour shared by every agent. At 21:06 UTC, 7 other queued bob-mac-capture runs also had no branch left; their cause was not checked.

[2026-12-23T04:35:28Z · bob-cli-134.1.3--2] macOS CI passed on the previous tree 6fce6007 (base e1c70167): run 51195270932, all four jobs green, so the hosted draft-link tests have now run and passed. Its renders showed two app problems and one fixture problem, now fixed but not yet through CI:
- A long title squeezed the link on a `((` row to a sliver at 620 pt. The link now keeps up to 160 pt.
- A disabled draft row printed Bob's reason twice in the detail strip, cut off at 620 pt. Every draft row now puts its action or reason on its own line, and the reason shows once.
- The draft-link images were shorter than the card, which hid the last footer line. They are now 480 pt tall.
The work is rebased onto 562830e3; the only conflict was two new functions at the same spot in Tests/Fixtures/fake-bob, both kept.
Checks on the final tree: swift build and all 3,822 portable tests pass; format lint exit 0; check-scripts passes; on a Mac scratch copy (deleted) typecheck-tests and the release bundle pass. All 48 picker states were drawn off screen on that Mac; the sheets reviewed (five of six states, both widths) look right. just docs-check fails only on bob-cli pages this work does not touch.
The latency in note #1 predates the row layout change and was measured without a window, so it does not cover it.

[2026-12-23T04:35:40Z · bob-cli-134.1.3--2] PROPOSED FOLLOW-UP: Long titles still squeeze the locator in the other capture pickers — CapturePickerRowView gives the title layout priority and the locator only a 260 pt maximum. This phase added a floor for `((` rows only (CapturePickerLinkWidth). Read from the code for `&`, `~`, `/` and `^`, not rendered with long titles.

[2026-12-23T04:35:46Z · bob-cli-134.1.3--2] PROPOSED FOLLOW-UP: just docs-check fails on bob-cli master b1fe365 — docs/reference/configuration.md is 6,007 words, over the 6,000 cap for reference/. Seen 2026-12-22 from bob-mac-capture, whose docs-check builds against bob-cli master.

[2026-12-23T04:35:52Z · bob-cli-134.1.3--2] The rate-limit follow-up in note #6 is done: ce274e64 on bob-mac-capture master makes macos-ci-check wait for the reset and retry the cancel. It needs no new bead.

[2026-12-23T06:26:23Z · bob-cli-134.1.3--3] macOS CI passed on the render-fixed tree (base 562830e3): run 51248646431, both required jobs green. Its images of all six (( picker states were reviewed at 620 and 760 pt in light, dark and Increase Contrast: links stay readable beside long titles, the two-edit line shows in full, and the disabled reason shows once in the detail strip.
The work was then rebased onto 35aa318b (5 newer commits). The only conflict was the script list in justfile; both additions are kept. docs/protocol.md went one word over its 6,000-word cap after the merge, so three words were cut from the creates_pomodoro row.
Checks on the merged tree: swift build and all 3,854 portable tests pass; format lint exit 0; check-scripts and docs-check pass; on a Mac scratch copy (deleted) the release bundle and typecheck-tests pass. The merged tree has not been through macOS CI yet, so its hosted tests are only type-checked; macos-ci-check --landed covers that after the push.
The docs follow-up in note #9 is done: docs-check now passes against bob-cli master, so it needs no new bead.

[2026-12-23T07:31:30Z · bob-cli-134.1.3--4] Landed and verified. bob-mac-capture 300d4f8118b64ce68422130245204848909f13ce is on origin/master, and its macOS CI is green: run 51267252707, jobs macos and scripts both passed. That covers the hosted tests on the merged tree, which note #11 had only type-checked.
- Before landing: run 51248646431 was green on the render-fixed tree (base 562830e3). Its images of all six (( picker states were reviewed at 620 and 760 pt in light, dark and Increase Contrast. The images from the landed run were not reviewed again.
- Local checks on the merged tree: swift build, 3,854 portable tests, format lint, check-scripts, docs-check, and on a Mac the release bundle and typecheck-tests.
- Latency (note #1) was within budget on the synthetic 2,345-note vault. It was measured before the row layout change and without a window, so neither that change nor on-screen paint is covered.
- epic-symbols: none.
Still open as PROPOSED FOLLOW-UP notes: #2, #3, #4 and #8. Notes #6 and #9 are already fixed.

## Dependencies

- **Depends on:** [bob-cli-134.1.1](bob-cli-134.1.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-134.1.2](bob-cli-134.1.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-134.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.1.3.md) | [bob-cli-134.1.3](bob-cli-134.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@300d4f8`](https://github.com/bobs-org/bob-mac-capture/commit/300d4f8118b64ce68422130245204848909f13ce) | feat(capture): link to tasks from the same capture in the (( picker | [bob-cli-134.1.3](bob-cli-134.1.3.md) | 2026-12-23 01:35:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-134.1.3--3][1] | Continue the phase: need notes on local checks, render fixes, latency and follow-ups before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.1.3.md

<!-- sase:referenced-by:end -->
