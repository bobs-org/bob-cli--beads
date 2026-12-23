# Bead: bob-cli-13m.1.6 — Expand clips from the keyboard and menu

[Bead Pages](../README.md) / [bob-cli-13m.1](bob-cli-13m.1.md) / bob-cli-13m.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.6` · **Size:** medium
**Created:** 2026-12-22 14:48:45 EST · **Closed:** 2026-12-23 08:30:10 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

## Description

mac-clips: handle star typing and menu picks, undo, queued keys and submit.

## Notes

[2026-12-23T08:03:40Z · bob-cli-13m.1.6] PROPOSED FOLLOW-UP: capture-perf-report times async spans wrongly — Scripts/capture-perf-report in bob-mac-capture pairs a signpost begin with its end by (pid, thread, name), but Swift can resume an async call on another thread. In a 200-sample Mac run, clip-expand really took p50 22 ms / p95 38 ms when paired by (pid, name), while the report printed p50 3535 ms over 166 spans. The existing parse, completion and preview spans in the same log show the same 2.3-2.6 s medians, so this predates this phase. Pair by signpost ID, or by (pid, name) for spans that never overlap.

[2026-12-23T08:03:46Z · bob-cli-13m.1.6] PROPOSED FOLLOW-UP: CaptureCopyTextSequenceTests.testNewCopySequenceCancelsTheOlderSequence is flaky on Linux — it failed once in the full portable suite and 3 of 40 times alone, on source and test files identical to bob-mac-capture 300d4f81. It counts on 8 Task.yield() calls being enough for the second copy. Already mentioned in a note on bob-cli-12c.1.2.

[2026-12-23T08:03:52Z · bob-cli-13m.1.6] Local work is done and uncommitted in bob-mac-capture; macOS CI has not run yet. Linux portable suite: 3,864 tests, only the known flaky copy-sequence test failed. Lint, 166 script tests and docs-check pass. On the Mac: build, bundle and test typecheck pass, and the 14 new hosted tests pass under a local XCTest stand-in. Latency on an M1 with real bob, a real pbpaste call and a scratch vault, 200 samples after 5 warm-ups: star to bullets p50 28.6 / p95 45.2 ms (budget 50); star to settled preview p50 50.3 / p95 71.9 ms (budget 150). Two earlier 40-sample runs whose stub also started sh and cat gave p95 51.9 and 44.6 ms for star to bullets.

[2026-12-23T09:11:38Z · bob-cli-13m.1.6--1] First macOS CI run (51282650538) had one red step, Test (2/2): 1 of 6,066 tests, CaptureClipExpansionHostedTests.testAMidLineStarIsJustText, a bug in this phase. When Bob took over 150 ms, "Reading clipboard…" replaced the status line, and a star left as text then showed "Ready" instead of the status that was there. The panel now puts that status back, and the test covers a slow reply every time. On the Mac under the local XCTest stand-in, the new test fails on the old code with the same message as CI, and all 14 clip tests pass in each of 5 runs, 4 of them under load. The Mac test typecheck passes and lint adds nothing. Still uncommitted; a second Scripts/macos-ci-check run is next.

[2026-12-23T11:05:36Z · bob-cli-13m.1.6--2] Second macOS CI run (51296192441) passed every step, on top of master 16adfdce. By then master had moved to 073770f9 with the Control-F Go To card, which edits the same panel files and conflicted with this work in docs/protocol.md, so the green result did not cover what would land. The work now sits on 073770f9. The conflict was docs only: both sides kept, with a few words trimmed to stay under the 6,000-word cap. One hosted case was added: pressing Control-F while Bob reads the clipboard opens Go To, and the late clip reply never edits the draft. On the merged tree: 3,920 portable tests, the docs gate and the Mac test typecheck pass, lint adds nothing, and the clip, Go To, SASE shortcut and alias suites pass on the Mac under the local XCTest stand-in. Still uncommitted; a third Scripts/macos-ci-check run is next.

[2026-12-23T11:55:13Z · bob-cli-13m.1.6--3] Third macOS CI run (51318317519) passed every required step on the tree that is about to land: e566fde640454af2861ea4fee765486078c91123, on top of master 073770f9. The working files hash to that same tree, and master had not moved when it was checked at 06:55 EST. The commit goes out through /sase_final next; Scripts/macos-ci-check --landed follows the push, and the bead stays open until that passes.

[2026-12-23T13:30:10Z · bob-cli-13m.1.6--4] Landed on bob-mac-capture master as 8e0b92f7 (feat(capture): expand %c* clips from the keyboard and menu). Scripts/macos-ci-check --landed passed: CI run 51326259591 tested that exact commit, and every required step in the macos and scripts jobs passed, including both test shards, lint, bundle, launch smoke test and reinstall. The push rebased the work from 073770f9 onto 20db131b, so the landed tree is d05af12e rather than the e566fde6 in note 6; merging the tested patch with 20db131b reproduces the landed tree exactly, with no conflicts. No epic symbols were left. The two PROPOSED FOLLOW-UP notes (capture-perf-report async timings, flaky testNewCopySequenceCancelsTheOlderSequence) are still open for triage.

## Dependencies

- **Depends on:** [bob-cli-13m.1.5](bob-cli-13m.1.5.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13m.1.7](bob-cli-13m.1.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.1.6.md) | [bob-cli-13m.1.6](bob-cli-13m.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@8e0b92f`](https://github.com/bobs-org/bob-mac-capture/commit/8e0b92f7892cda9798b0981be43f65a9efaacda5) | feat(capture): expand %c\* clips from the keyboard and menu | [bob-cli-13m.1.6](bob-cli-13m.1.6.md) | 2026-12-23 06:56:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Attribute precommit counts, stops and landed waits for the approved bob-cli-13b comparison | 1 |
| read-by | [agent:bob-cli-13m.1.6--3][2] | Continue the bead: confirm recorded results and landing steps before committing | 1 |
| read-by | [agent:bob-cli-13m.1.7][3] | Evidence commits and verified behavior for the decision record | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.1.6.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
