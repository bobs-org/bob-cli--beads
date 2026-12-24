# Bead: bob-cli-15n.4.2 — Keep TODO paint current and settle previews within 150 ms on the Mac

[Bead Pages](../README.md) / [bob-cli-15n.4](bob-cli-15n.4.md) / bob-cli-15n.4.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.land.md) · **Assignee:** `bob-cli-15n.4.2` · **Size:** medium
**Created:** 2026-12-24 10:29:28 EST
**Plan:** [202612/live\_todo\_preview\_latency\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/live_todo_preview_latency_1.md)

## Description

mac-settle: Guard deferred and restored marks, profile and fix scheduling with the optimized CLI, and prove paired end-to-end Mac timings and hosted behavior.

## Notes

[2026-12-24T19:04:54Z · bob-cli-15n.4.2] Evidence before landing (Mac app work is uncommitted in bob-mac-capture until CI passes).

REVISIONS. Old pair: app a9e58662 + bob 7209b3c03 (grammar 61). New pair: Mac worktree on f9bdd1e2 + bob 88ffba244 (grammar 62). Both release builds, synthetic vault for the app runs, same machine. After the measured build only formatting changed (two forEach calls became for loops, plus swift format on applyLivePreview); that tree compiles, bundles and type-checks on the Mac.

PROFILE BEFORE THE CHANGE (metadata only, p50): key to analysis start 47-54 ms and preview asked to preview running 56-70 ms were both waits for the main thread to draw. Bob itself took 9-13 ms to parse and 12-15 ms to preview; applying took about 0.5 ms. So over 100 ms per settle was waiting, not work.

FIX. The parse now starts off the main thread as the key arrives, and its preview follows as soon as that same parse and its picker decision allow one. An answer already on hand is applied with the parse, in one redraw. Clipboard drafts, rewrites, pickers and held previews still wait as before; the settle signpost still fires after application.

PREVIEW-SETTLED on the Mac, p50/p95/max ms, 20 final edits per run, all 20 settled in every run, order old-new-new-old, on battery (57 to 55%), load falling from 25 to 3:
- New task: old 166/997/1115 and 124/152/236; new 47/55/56 and 45/50/53
- Short note: old 163/502/678 and 127/146/157; new 52/58/60 and 54/66/75
- Medium note: old 158/367/437 and 157/339/398; new 58/144/151 and 54/58/60
- Long note: old 263/378/392 and 271/388/393; new 56/65/68 and 55/59/60
Every case is at or under 150 ms p95 in every new run. The slowest, medium run 1, had 4 settles of 128-151 ms: Bob's dry run took about 50 ms under load, landed just after the parse was drawn, and waited for one more redraw.
keystroke-to-paint p95: new 50-69, old 65-337. Gold was painted in every new run and in no old run.

STRICTER VIEW. Wall clock from the final key, measured by the driver, also counts AppKit's delay before the app hears the key and the last redraw. Pooled 40 per side, p50/p95/max: new task 122/144/154, short 136/161/170, medium 147/162/164, long 144/170/184. Three of four are over 150 ms p95 on that measure (old p95: 1308, 703, 480, 621). The gate is the preview-settled signpost, which passes.

COST. In fast bursts (35 ms apart) there is now about one parse and one preview per key: 62 each for about 67 edits, up from 27 and 20, because the old redraw waits hid the keys in between. That is within the accepted one process per lane per keystroke.

CLI ON THE MAC (20 samples, warm live vault read-only, old then new, p50/p95 ms): parse-after-commit 7.6/9.0 then 7.8/8.8 (gate 25). parse-plain 10.0/21.8 then 7.8/8.6. parse-typed 33.1/35.8 then 30.4/35.6. parse-link 8.3/9.0 then 7.7/8.3. dry-run-plain 12.0/13.8 then 11.8/15.4. dry-run-typed 36.2/39.0 then 33.4/35.1. dry-run-routed 23.2/25.4 then 22.0/25.9. dry-run-link 377/426 then 338/385. dry-run-note-edit short 12.5/14.0 then 11.5/14.0, medium 32.4/33.4 then 30.3/33.9, long 57.7/60.8 then 38.6/45.6. Largest rise 11% (dry-run-plain p95); none over 20%.

CHECKS. Mac: bundle.sh and typecheck-tests pass on the final tree; 1,620 scheduling tests passed with 0 failures on the tree before the formatting edit, run through a stand-in XCTest runner. SnoozeWakeHUDTests, NotificationServiceTests and CaptureFileUnderPanelTests were not run there and rely on CI. athena: format lint, swift test (4,070 passes) and docs-check pass. check-scripts: 1 of 132 in test_macos_ci_check.py failed under heavy load (test_sigint_after_push, a 4 s wait) and passed when rerun alone; the other script tests pass. The live vault had no changed files afterwards.

STILL OPEN: macos-ci-check, comparing the live-todo task, note and closed renders with run 51579217889, landing, and macos-ci-check --landed.

[2026-12-24T19:04:59Z · bob-cli-15n.4.2] PROPOSED FOLLOW-UP: a Pomodoro-link draft takes about 340 ms to preview on the Mac — the dry-run-link benchmark lane is 377/426 ms p50/p95 on bob 7209b3c03 and 338/385 ms on 88ffba244, over the 150 ms preview budget on both, so this phase did not cause it. A plain task-link draft takes about 10 ms. No tracking bead found.

[2026-12-24T19:05:04Z · bob-cli-15n.4.2] PROPOSED FOLLOW-UP: bob-mac-capture test_macos_ci_check.py test_sigint_after_push can fail on a loaded host — it waits 4 s; it failed once in a full check-scripts run on athena under heavy load and passed alone in 1.1 s. The tested script is unchanged by this phase.

[2026-12-24T19:48:33Z · bob-cli-15n.4.2--1] macOS CI and render evidence (before landing).

CI. Scripts/macos-ci-check passed: run 51649659936, throwaway commit e3d85c2c, tree 8522a79a9ddf28fd6ef714229d768392f27f6220 on parent f9bdd1e2. Both required jobs (scripts, macos) and every required step passed, including Build, both test shards, format lint, Bundle, signature, launch smoke test and reinstall. The uncommitted worktree hashes to that same tree, so what CI tested is what lands. This also covers the three suites not run on the Mac.

RENDERS, compared by pixel.
- With green run 51579217889: all 42 live-todo-*.png are identical. 47 other shared images differ and 60 are new.
- With run 51627622345, the green master run of our exact parent f9bdd1e2: same 1,598 images, 1,591 identical. So 40 of the 47 (all transfer-card) and the 60 new images came from the commits already on master, not from this change.
- The other 7 change on every run and are not visual changes: 'overdue N m' clock text in agenda-conflict-band, agenda-current-620 and agenda-heavy-620, and the random temp-folder ID in the four refs-copy-card images.
Looked at the task (armed warning, 2 TODOs), note (new drawer folded in) and closed (dimmed TODOs) images in dark and light at minimum width: all correct.

REBASE. bob-mac-capture master is still f9bdd1e2 and bob-cli-15o.1.7 has not landed, so the Mac timings in note 1 still apply.

STILL OPEN: land the commit, then macos-ci-check --landed.

## Dependencies

- **Depends on:** [bob-cli-15n.4.1](bob-cli-15n.4.1.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15n.4.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.4.2.md) | [bob-cli-15n.4.2](bob-cli-15n.4.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@a6bb21c`](https://github.com/bobs-org/bob-mac-capture/commit/a6bb21caca54b69a2367b65e03750068b1b3b6d2) | perf(capture): settle previews within 150 ms and keep TODO paint current | [bob-cli-15n.4.2](bob-cli-15n.4.2.md) | 2026-12-24 14:49:18 EST |
