# Bead: bob-cli-13b.4 — Try Intel Macs for precommit checks

[Bead Pages](../README.md) / [bob-cli-13b](README.md) / bob-cli-13b.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.4` · **Size:** small
**Created:** 2026-12-22 13:25:32 EST · **Closed:** 2026-12-23 07:21:16 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

## Description

intel: run five fresh checks on macos-26-intel, adopt it for precommit checks only if they meet the bar, and record the numbers either way.

## Notes

[2026-12-23T07:33:00Z · bob-cli-13b.4] Intel trial started. In bob-mac-capture, ci.yml now picks macos-26 for pushes to master and macos-26-intel for everything else (one runs-on line, uncommitted, on base 300d4f81). A monitor runs five fresh Scripts/macos-ci-check runs on those files, at most two at once, and stops starting new ones after one that does not pass. Its queue limit is 30 minutes instead of 4 hours, because a wait over 5 minutes already misses the bar. Driver, logs and report: /tmp/bob-cli-13b.4/ (trial.sh, report.py, check-N.log). Apple silicon numbers for the same Swift files, from green master run https://github.com/bobs-org/bob-mac-capture/actions/runs/51267252707: 7161 tests (1119 + 6042, 2 skipped by XCTest), 17m26s queue, 34m17s run, 51m44s push to green. Remaining: judge the bar, write docs/develop/ci.md either way, keep or revert ci.yml, land, --landed, close.

[2026-12-23T10:18:39Z · bob-cli-13b.4--1] Intel trial verdict: NOT adopted; every run stays on macos-26 and ci.yml is unchanged. All three conditions failed. Checks on one tree (c54ef761), pushed 2026-12-23 07:34:13, 07:34:18, 08:41:22 and 08:57:44 UTC: runs 51277228740 (green, 7161 tests), 51277243789 (green, 7161 tests), 51289153597 (red), 51292164084 (red); check 5 was not started. Waits 11m14s, 27m14s, 0m11s, 6m10s (limit 5 minutes). Push to green 66m59s and 83m18s, median 75m08s (limit 50 minutes). The five-job account limit does not explain the waits of checks 1 and 4: at most four of our Mac jobs were running. For comparison, 13 macos-26 runs pushed 04:21 to 08:31 UTC that went green took a median of 79m48s from push to green and 34m44s of run time. Recorded in bob-mac-capture docs/develop/ci.md under "Intel Macs: tried and not adopted". Remaining: land that docs commit, --landed, close.

[2026-12-23T10:18:47Z · bob-cli-13b.4--1] PROPOSED FOLLOW-UP: two bob-mac-capture tests depend on wall-clock time and failed once each in the Intel trial, after passing twice on the same files (runs 51277228740 and 51277243789). (1) CaptureCoreTests.SaseCompletionRowsTests/testALongHeldListNarrowsWithinAFrame, SaseCompletionRowsTests.swift:231, run 51292164084: 59.6 ms against a 50 ms limit. (2) BobMacCaptureTests.CaptureAliasTipPanelTests/testItemStartHashShowsBackslashTip, CaptureAliasTipPanelTests.swift:712, run 51289153597: waitUntil timed out before the alias tip appeared. Neither was changed for the trial. I saw them fail only on macos-26-intel, which was not adopted, so this is low priority unless they also fail on macos-26.

[2026-12-23T12:21:16Z · bob-cli-13b.4--2] Closed after the landed check passed. Verdict: Intel Macs were not adopted for precommit checks. The trial missed all three conditions (two of four checks failed and a fifth was not started, three of four waits passed 5 minutes, median push to green 75m08s against 50 minutes), so ci.yml stays on macos-26. Landed in bob-mac-capture as docs commit 073770f9c526f9aa46114ae02cb8f9dc08882a9b, section "Intel Macs: tried and not adopted" in docs/develop/ci.md. Verified: just check-scripts and every docs-check gate before the commit, then Scripts/macos-ci-check --landed exit 0 on that SHA: https://github.com/bobs-org/bob-mac-capture/actions/runs/51307903105 (macos and scripts jobs green, pushed 10:19:53 UTC, done 12:19:08 UTC). epic-symbols had no entries. Note #3 holds the one proposed follow-up.

## Dependencies

- **Depends on:** [bob-cli-13b.1](bob-cli-13b.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13b.2](bob-cli-13b.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.4.md) | [bob-cli-13b.4](bob-cli-13b.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@073770f`](https://github.com/bobs-org/bob-mac-capture/commit/073770f9c526f9aa46114ae02cb8f9dc08882a9b) | docs(ci): record why precommit checks stay on Apple silicon | [bob-cli-13b.4](bob-cli-13b.4.md) | 2026-12-23 05:19:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.land][1] | Map leftover issues onto this phase | 1 |
| read-by | [agent:bob-cli-13b.4--1][2] | Need the phase scope, notes and trial bar | 1 |
| read-by | [agent:bob-cli-13b.land][3] | Need the child scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.land.md

<!-- sase:referenced-by:end -->
