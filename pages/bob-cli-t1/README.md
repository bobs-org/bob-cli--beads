# Bead: bob-cli-t1 — Make the capture panel's keystroke lanes fast and keep them fast

[Bead Pages](../README.md) / bob-cli-t1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.land`
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-03 13:05:32 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_latency.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md

<!-- sase:links:end -->

## Description

Typing in Bob Mac Capture paints completion rows and settles previews within measured Mac p95 budgets. bob stops rebuilding vault-wide facts and running quadratic scans on every keystroke, commits stop deleting caches, and the panel holds the last good answer instead of blanking or killing slow lanes. A benchmark, CI counter guards, and one decisions record keep it that way.

## Notes

[2026-12-02T17:34:49Z · ha] DISCOVERED ISSUE: master is red on lint and 4 lib tests after t1 cache commits (found verifying 0a404bec, which only touches capture rewrite/alias). CI run 46928976166 on 0a404bec: (1) just lint (cargo clippy -D) fails: clippy::collapsible_if at src/native/capture_drawers.rs:491 and :648 and src/native/relation_labels/scan.rs:224 and :490 (cbf6980a, t1.4); dead_code discover_open_only at src/native/capture_dependency_tasks.rs:1057 and items_after_test_module at src/native/capture_complete/cli.rs:580 (c8974a5f, t1.6). Reproduced locally with just lint (rc 101). (2) lib tests failing beyond the known pandoc meet_route set (bob-cli-sy): pomodoro_themes::tests::unchanged_ttl_sweep_does_not_rewrite_theme_cache_views (cache view writes [3,3,3] vs [2,2,2]), relation_labels::tests::catalog_scan_prunes_vanished_vaults_and_sweeps_orphan_files ('vanished cache is primed'), prose::relocate::tests::relocation_round_trip_keeps_shortest_fragments_and_path_forms and prose::convert::inline::tests::extract_then_inline_preserves_eligible_sections (InlineRefusal stub-missing) -- all in modules last changed by cbf6980a/4bba3521. tests/cli was 4582/4582 green. Also rustc warns duplicated #[test] at src/native/capture_project_note.rs:1116 and noop clone at src/native/records/render.rs:3451.

[2026-12-02T19:09:09Z · ha.w0--code] 🔒 t1-note.txt -n

[2026-12-02T19:34:51Z · 1j7--code] mac-hold ZStack regression (bob-cli-t1.10 / eb6d9ef4): PreviewPane stacked every previewContent sibling on the z-axis, so multi-part cards (close + pomodoro_blocks, batches, budget meters, task blocks) overlapped. Fix is in bob-mac-capture only: PreviewPane .ready/.updating now hosts previewContent in a leading VStack(spacing: 6) and puts the updating glyph in a top-trailing overlay; hold timing and dim stay as updating_cue=dim. Hosted test testPreviewPaneStacksCloseCardAndPomodoroBlocksWhenReadyAndHeld covers ready and held with pomodoro-close-blocks.json. bob-cli-t1.14 should re-check a multi-part close preview by typing x with a running Pomodoro. Plan: plan:202612/capture_preview_stack_overlap.md. The fixing commit is this tale's bob-mac-capture stitch.

[2026-12-02T20:02:57Z · ha.w0--2] DISCOVERED ISSUE: bob-mac-capture master eb6d9ef4 (t1.10 hold-preview, run 46948177389) fails the Test step with 7 assertion failures, not a 20-minute watchdog hang. Failed cases: CapturePanelModelTests testClosePendingListPreviewsTrimmedDraftWithCloseDisabled, testInvalidBareXSelectionBlocksSubmissionAndClearsStaleCard, testLogPendingPreviewsTrimmedDraftWithCloseDisabled, testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal, testStartPendingListPreviewsTrimmedDraftWithStartDisabled; CapturePreviewHoldHostedTests testUpdatingCueAppearsOnlyAfterGrace (timeout: cue must appear on the held card); CaptureRelationPanelTests testRelationCardRenamePreviewKeepsLatest (15s timeout, preview nil vs "prompted by now"). Lint and Build succeeded. Last green master was d08be92. Recorded from bob-cli-sz.2 while comparing exact-SHA CI; do not fix here. -n

[2026-12-02T20:03:01Z · 1j7--code] DISCOVERED ISSUE: macOS CI Test on t1.10 (eb6d9ef4) is red, independent of the PreviewPane stack-overlap fix. Same failures on master and on the stack-overlap precommit snapshot a6ef5876: Close/Start/Log pending list tests get primaryActionTitle Capture instead of Close/Start; testUpdatingCueAppearsOnlyAfterGrace never reaches cueVisible (idle after 1s); testRelationCardRenamePreviewKeepsLatest times out. testPreviewPaneStacksCloseCardAndPomodoroBlocksWhenReadyAndHeld passed (4.5s) on the snapshot. t1.14 / whoever next touches CapturePanelModel should treat those Test failures as t1.10 leftovers, not as a stack-overlap regression.

[2026-12-02T21:31:03Z · ha.w0--5] DISCOVERED ISSUE: bob-mac-capture master 3cdae5a7 (t1.11.1.2 preview isolate, run 46970777486) fails Build, so Test is skipped. Errors: invalid redeclaration of preview() at CapturePanelModel.swift:8750 (let preview: CapturePreviewPresentationState vs func preview()) and CapturePanelView.swift:2037 cannot call value of non-function type CapturePreviewPresentationState. Lint succeeded. Recorded from bob-cli-sz.2 after rebasing Go To work onto that SHA. Do not fix here; t1.11.1.2 closed without macOS CI (Mac host timed out).

[2026-12-02T21:49:15Z · ha.w0--6] DISCOVERED ISSUE corroboration of note #6: bob-mac-capture master 2ddcd36d (t1.11.1.3 completion_state isolate, run 46975401850) still fails Build with the same preview() redeclaration (CapturePanelModel.swift:8848 func preview() vs let preview: CapturePreviewPresentationState; CapturePanelView.swift:2048 cannot call model.preview()). Lint succeeded; Test skipped. Recorded from bob-cli-sz.2 after rebasing Go To work onto that SHA. Do not fix in sz; t1.11.1.4 is in_progress.

[2026-12-02T22:29:57Z · ha.w0--7] DISCOVERED ISSUE corroboration of notes #6/#7: bob-mac-capture master 45bbf532 (t1.11.1.4 presentation worker) still has the preview() redeclaration at CapturePanelModel.swift:836 let preview: CapturePreviewPresentationState vs :8887 func preview(); CapturePanelView still calls model.preview(). t1.11.1.4's macos-ci-check snapshot 50e0c321 (base 2ddcd36d, run 46983784113) renamed the property to previewPresentation and Lint/Build succeeded; that rename did not land in 45bbf532. Master run 46983980697 is the exact-SHA job (Lint green, Build in progress at recording). Do not fix in sz.

[2026-12-02T22:35:40Z · ha.w0--8] DISCOVERED ISSUE corroboration of notes #6/#7/#8: bob-mac-capture master 45bbf532 (t1.11.1.4 presentation worker, run 46983980697) failed Build with the same preview() redeclaration (CapturePanelModel.swift:8887 func preview() vs let preview: CapturePreviewPresentationState; CapturePanelView.swift:2048 cannot call model.preview()). Lint succeeded; Test skipped. Same job also reported main-actor isolated static methods in a nonisolated context (taskCatalogIndex, dependencyPickerIndex), BlockIDPickerIndex.count, and a CapturePresentationWorker initializer mismatch. t1.11.1.4 snapshot 50e0c321 still has the previewPresentation rename that origin 45bbf532 lacks. Recorded from bob-cli-sz.2 after the exact-SHA master run finished. Do not fix in sz.

[2026-12-02T22:46:47Z · ha.w0--9] Origin cde14982 landed the previewPresentation rename that notes #6/#7/#8/#9 recorded as missing on 3cdae5a7/2ddcd36d/45bbf532. Clash is gone from origin source (let previewPresentation vs func preview()). Master run 46987643301 Lint green, Build in progress at recording. Recorded from bob-cli-sz.2 after rebasing Go To work onto that SHA. Do not fix in sz.

[2026-12-02T23:32:59Z · hd--1] DISCOVERED ISSUE: t1.9 lane flake. CaptureCoreTests.BobProcessClientTests.testCancelledTaskBeforeStartDoesNotBlockTheLane (Tests/CaptureCoreTests/BobProcessClientTests.swift:243, added in 1210957e 'resume cancelled lane waiters') hung on bob-mac-capture master cde14982, run 46987643301, until the 20-minute Test watchdog killed xctest after 318 test cases. The hang sample shows every thread parked in __workq_kernreturn or mach_msg with no BobProcessClient frames, so an awaited continuation never resumed. The test passed in 0.06-0.17s on the four earlier runs that reached Test (d08be92b, eb6d9ef4, 4fedae8c, 6e50efe1) and again in 0.062s on run 46992253716 (fd747384, a tree identical to cde14982). BobProcessClient.swift and its tests are unchanged since 4fedae8c. Fail rate: 1 of 6 observed CI runs; not reproduced serially. Impact: when it hangs, every later suite is skipped and Bundle/smoke/install never run. If the race is real in the app, a parse cancelled before it starts could leave a lane waiter unresumed and stall later parses on that lane. Hang samples are in run 46987643301's test-hang-samples artifact.

[2026-12-03T04:08:34Z · bob-cli-t1.11.1.land] LAND AUDIT update from bob-cli-t1.11.1.land: mac commit 1a9631e2 has successful exact-SHA push CI run 47026568175; verification snapshot baa7950b has the identical tree and run 47026931765 also passed every macOS gate. This supersedes the earlier compile and 47-picker-test failures. Green tests alone do not finish t1.11: updatePickerFilter (>80 candidates) and presentPicker clear held rows before worker completion; pure completion/menu shaping still runs on main; concurrent Gap Note commit 6671b3aa forwards every session change through CapturePanelModel.objectWillChange. Also the old t1.10 pending-label regression was masked by t1.11.1.4 test edits: Close/Start assertions became Capture, despite docs/capture-previews.md requiring disabled Close/Start. Retaining these repairs in a medium tale under t1.11.1, with its coder closing t1.11.1 then phase t1.11. The t1.9 cancellation hang and live Mac timings remain with this containing epic / t1.14; neither is claimed fixed by one green run.

[2026-12-03T07:59:13Z · bob-cli-t2.land] DISCOVERED ISSUE corroboration from bob-cli-t2.land (routing PROPOSED FOLLOW-UPs t2.1 #1, t2.2 #1, t2.3 #1, t2.5 #1, t2.6 #2): at bob-cli master eb75da6f, just check still stops at clippy on the note #1 sites from t1.4 cbf6980a / t1.6 c8974a5f (collapsible_if capture_drawers.rs:491 and :648, relation_labels/scan.rs:224 and :490; items_after_test_module capture_complete/cli.rs:584), and cargo test --workspace still fails the same 4 lib tests (pomodoro_themes unchanged_ttl_sweep [3,3,3] vs [2,2,2], prose inline extract_then_inline stub-missing areas/owner.md, prose relocate relocation_round_trip, relation_labels catalog_scan_prunes_vanished_vaults). No Gap Notes code involved; no separate task filed.

[2026-12-03T08:13:35Z · ha.w0--l] DISCOVERED ISSUE: bob-mac-capture master 5b326c4f (t1.13 cache completion snapshots and lazy history, run 47063060923) fails Build, so Test is skipped. Error: CapturePanelModel.swift:13671 argument 'omittedClosedTasks' must precede argument 'preservingBudget'. The presentPicker call in the closed-history merge path passes preservingBudget / preservingSelection before omittedCl

… and 8972 more characters

## Attachments

- 🔒 t1-note.txt · text/plain · 674 bytes (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-t1.1](bob-cli-t1.1.md) | Capture lane benchmark, baseline, and performance runbook | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.10](bob-cli-t1.10.md) | Hold the last good card and rows; never spinner-blank per keystroke | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.11](bob-cli-t1.11.md) | Narrow the main-actor keystroke surface in CapturePanelModel | ✓ closed | large | 2026-12-02 | 1 | 0 |
| [bob-cli-t1.12](bob-cli-t1.12.md) | Hidden-lazy refs refresh, staggered post-submit refreshes, cheaper panel show | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.13](bob-cli-t1.13.md) | App-memory snapshots for open-task pickers and type menus | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.14](bob-cli-t1.14.md) | Mac acceptance, session gate verdict, and the latency decision record | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.2](bob-cli-t1.2.md) | Mac keystroke signposts and the capture-perf-report script | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.3](bob-cli-t1.3.md) | Linearize the mention scan and scope mention mirrors to the edit | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.4](bob-cli-t1.4.md) | Patch, never delete, the drawer and relation-label caches | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.5](bob-cli-t1.5.md) | One shared request context for capture --dry-run | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.6](bob-cli-t1.6.md) | Cached dependency-task facts and opt-in open-first task payloads | ✓ closed | medium | 2026-12-02 | 1 | 2 |
| [bob-cli-t1.7](bob-cli-t1.7.md) | Lean task-bearing target scans for +, :, /, @, and \[\[ | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.8](bob-cli-t1.8.md) | capture-related back under its 50 ms gate with counter guards | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.9](bob-cli-t1.9.md) | Latest-wins lanes, zero-debounce alias handoff, one completion per gesture | ✓ closed | medium | 2026-12-02 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t1: Make the capture panel's keystroke lanes fast and keep them fast [closed]"]
    n1["bob-cli-t1.1: Capture lane benchmark, baseline, and performance runbook [closed]"]
    n2["bob-cli-t1.10: Hold the last good card and rows; never spinner-blank per keystroke [closed]"]
    n3["bob-cli-t1.11: Narrow the main-actor keystroke surface in CapturePanelModel [closed]"]
    n4["bob-cli-t1.11.1: Narrow CapturePanelModel's keystroke work [closed]"]
    n5["bob-cli-t1.11.1.1: Isolate editor and parse observation and cache the draft text [closed]"]
    n6["bob-cli-t1.11.1.2: Isolate preview observation without weakening freshness [closed]"]
    n7["bob-cli-t1.11.1.3: Isolate completion and picker observation [closed]"]
    n8["bob-cli-t1.11.1.4: Prepare completion and picker presentations away from the main actor [closed]"]
    n9["bob-cli-t1.12: Hidden-lazy refs refresh, staggered post-submit refreshes, cheaper panel show [closed]"]
    n10["bob-cli-t1.13: App-memory snapshots for open-task pickers and type menus [closed]"]
    n11["bob-cli-t1.14: Mac acceptance, session gate verdict, and the latency decision record [closed]"]
    n12["bob-cli-t1.15: Finish the capture-latency epic — repair its regressions and take the Mac acceptance [closed]"]
    n13["bob-cli-t1.15.1: Fix t1's clippy sites, cache-sweep regressions, and the request-cache leak [closed]"]
    n14["bob-cli-t1.15.2: Make bob-mac-capture master build, finish t1.13's tests, and stop the lane-turn leak [closed]"]
    n15["bob-cli-t1.15.3: Measure the Mac acceptance and record it in the runbook and decision record [closed]"]
    n16["bob-cli-t1.2: Mac keystroke signposts and the capture-perf-report script [closed]"]
    n17["bob-cli-t1.3: Linearize the mention scan and scope mention mirrors to the edit [closed]"]
    n18["bob-cli-t1.4: Patch, never delete, the drawer and relation-label caches [closed]"]
    n19["bob-cli-t1.5: One shared request context for capture --dry-run [closed]"]
    n20["bob-cli-t1.6: Cached dependency-task facts and opt-in open-first task payloads [closed]"]
    n21["bob-cli-t1.7: Lean task-bearing target scans for +, :, /, @, and [[ [closed]"]
    n22["bob-cli-t1.8: capture-related back under its 50 ms gate with counter guards [closed]"]
    n23["bob-cli-t1.9: Latest-wins lanes, zero-debounce alias handoff, one completion per gesture [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n4 --> n6
    n4 --> n7
    n4 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n12 --> n13
    n12 --> n14
    n12 --> n15
    n0 --> n16
    n0 --> n17
    n0 --> n18
    n0 --> n19
    n0 --> n20
    n0 --> n21
    n0 --> n22
    n0 --> n23
    n1 -.-> n11
    n1 -.-> n17
    n1 -.-> n18
    n2 -.-> n3
    n2 -.-> n11
    n3 -.-> n10
    n3 -.-> n11
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n9 -.-> n10
    n9 -.-> n11
    n10 -.-> n11
    n13 -.-> n15
    n14 -.-> n15
    n16 -.-> n9
    n16 -.-> n11
    n16 -.-> n23
    n17 -.-> n11
    n17 -.-> n19
    n17 -.-> n20
    n18 -.-> n11
    n18 -.-> n19
    n19 -.-> n11
    n20 -.-> n10
    n20 -.-> n11
    n20 -.-> n21
    n21 -.-> n11
    n21 -.-> n22
    n22 -.-> n11
    n23 -.-> n2
    n23 -.-> n11
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.1/README.md) | [bob-cli-t1.1](bob-cli-t1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.10/README.md) | [bob-cli-t1.10](bob-cli-t1.10.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) | [bob-cli-t1.11](bob-cli-t1.11.md) | 0 |
| [bbugyi200.athena.bob-cli-t1.11.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.1.md) | [bob-cli-t1.11.1.1](bob-cli-t1.11.1.1.md) | 2 |
| [bbugyi200.athena.bob-cli-t1.11.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.2.md) | [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) | 2 |
| [bbugyi200.athena.bob-cli-t1.11.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md) | [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) | 2 |
| [bbugyi200.athena.bob-cli-t1.11.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.4.md) | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 8 |
| [bbugyi200.athena.bob-cli-t1.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md) | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 7 |
| [bbugyi200.athena.bob-cli-t1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.12.md) | [bob-cli-t1.12](bob-cli-t1.12.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.13/README.md) | [bob-cli-t1.13](bob-cli-t1.13.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.14/README.md) | [bob-cli-t1.14](bob-cli-t1.14.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.15.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.1/README.md) | [bob-cli-t1.15.1](bob-cli-t1.15.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.15.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.15.2.md) | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 5 |
| [bbugyi200.athena.bob-cli-t1.15.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.3/README.md) | [bob-cli-t1.15.3](bob-cli-t1.15.3.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.15.land.md) | [bob-cli-t1.15](bob-cli-t1.15.md) | 3 |
| [bbugyi200.athena.bob-cli-t1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.2/README.md) | [bob-cli-t1.2](bob-cli-t1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.3/README.md) | [bob-cli-t1.3](bob-cli-t1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.4/README.md) | [bob-cli-t1.4](bob-cli-t1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.5/README.md) | [bob-cli-t1.5](bob-cli-t1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.6.md) | [bob-cli-t1.6](bob-cli-t1.6.md) | 2 |
| [bbugyi200.athena.bob-cli-t1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.7/README.md) | [bob-cli-t1.7](bob-cli-t1.7.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.8/README.md) | [bob-cli-t1.8](bob-cli-t1.8.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.9.md) | [bob-cli-t1.9](bob-cli-t1.9.md) | 3 |
| [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) | [bob-cli-t1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5b575c3`](https://github.com/bobs-org/bob-cli/commit/5b575c3d37c702768918772c970297542a8a66e9) | feat(dev): add capture-lane benchmark and Mac/athena baselines | [bob-cli-t1.1](bob-cli-t1.1.md) | 2026-12-02 09:44:20 EST |
| bob-mac-capture | [`bob-mac-capture@1afefba`](https://github.com/bobs-org/bob-mac-capture/commit/1afefba0e7513eef8593dec405d028b6ce74f9a9) | feat(capture): add Signposts perf spans and capture-perf-report tool | [bob-cli-t1.2](bob-cli-t1.2.md) | 2026-12-02 09:44:34 EST |
| bob-mac-capture | [`bob-mac-capture@b5393e2`](https://github.com/bobs-org/bob-mac-capture/commit/b5393e280a5dac44e0d8f4cd1eaf7cac24125ee8) | perf(capture): defer hidden refreshes and stagger show work | [bob-cli-t1.12](bob-cli-t1.12.md) | 2026-12-02 10:10:32 EST |
| bob-cli | [`cbf6980`](https://github.com/bobs-org/bob-cli/commit/cbf6980a4a92ff5d7feb9fc8f78dc1c556b4779c) | perf(capture): retain touched cache facts across writes | [bob-cli-t1.4](bob-cli-t1.4.md) | 2026-12-02 10:17:57 EST |
| bob-mac-capture | [`bob-mac-capture@bb97702`](https://github.com/bobs-org/bob-mac-capture/commit/bb9770227529d69089c93871944d2aeefdc42500) | feat(capture): keep in-flight lanes and fetch one token-start pool | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 10:38:52 EST |
| bob-cli | [`4c25ad6`](https://github.com/bobs-org/bob-cli/commit/4c25ad6d1821ea47e5b4a1a1004fdafcb769a572) | perf(capture): scale mention scan and dependency graph linearly | [bob-cli-t1.3](bob-cli-t1.3.md) | 2026-12-02 10:40:46 EST |
| bob-cli | [`c8974a5`](https://github.com/bobs-org/bob-cli/commit/c8974a5f3220e8a3145d6fbbd71804de8c347d15) | feat(capture): cache dependency facts and add open-first results | [bob-cli-t1.6](bob-cli-t1.6.md) | 2026-12-02 11:35:11 EST |
| bob-cli | [`4bba352`](https://github.com/bobs-org/bob-cli/commit/4bba352171b7a122276a72a31aeaaaed0f6d0cee) | perf(capture): share one request context for capture --dry-run | [bob-cli-t1.5](bob-cli-t1.5.md) | 2026-12-02 11:43:58 EST |
| bob-mac-capture | [`bob-mac-capture@1210957`](https://github.com/bobs-org/bob-mac-capture/commit/1210957ed313a212c13e5e5266a33e8428f09d26) | fix(capture): resume cancelled lane waiters and fetch token-start pools once | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 11:46:40 EST |
| bob-cli | [`73ad962`](https://github.com/bobs-org/bob-cli/commit/73ad962f2f8c3b3eea8aa9cf65fbfeed81aca8fb) | test(capture): tolerate cache write contention in warm-cache test | [bob-cli-t1.6](bob-cli-t1.6.md) | 2026-12-02 12:18:22 EST |
| bob-mac-capture | [`bob-mac-capture@d08be92`](https://github.com/bobs-org/bob-mac-capture/commit/d08be92bea619bc5bf5fd0d2e3ac259eb21ba652) | fix(capture): seed picker filter when Bob's token-start query is empty | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 12:39:14 EST |
| bob-cli | [`d6bbf9b`](https://github.com/bobs-org/bob-cli/commit/d6bbf9bdbda99702ba4ca46a8a8fd067be12f1f9) | feat(capture): add link-lanes scan with cached wikilink index | [bob-cli-t1.7](bob-cli-t1.7.md) | 2026-12-02 13:35:46 EST |
| bob-mac-capture | [`bob-mac-capture@eb6d9ef`](https://github.com/bobs-org/bob-mac-capture/commit/eb6d9ef4e5407e31b30e8ad2ba8220612035a16a) | feat(capture): hold the last-good preview card across keystrokes | [bob-cli-t1.10](bob-cli-t1.10.md) | 2026-12-02 13:56:44 EST |
| bob-cli | [`f895e94`](https://github.com/bobs-org/bob-cli/commit/f895e94e00d0de993d08dacccf356b44bbc1d59d) | perf(capture): cache archive pairs and drop related wall-clock gates | [bob-cli-t1.8](bob-cli-t1.8.md) | 2026-12-02 14:20:51 EST |
| bob-cli | [`e85a726`](https://github.com/bobs-org/bob-cli/commit/e85a7268c7763e08eb69dd31bc83e5b731634f73) | docs(capture): register editor\_state observation and plainDraft cache guards | [bob-cli-t1.11.1.1](bob-cli-t1.11.1.1.md) | 2026-12-02 15:35:41 EST |
| bob-mac-capture | [`bob-mac-capture@666ebee`](https://github.com/bobs-org/bob-mac-capture/commit/666ebee85aad2f92a248e4c047a3ae57025bc610) | feat(capture): isolate editor and parse observation and cache plainDraft | [bob-cli-t1.11.1.1](bob-cli-t1.11.1.1.md) | 2026-12-02 15:36:20 EST |
| bob-cli | [`612f1f4`](https://github.com/bobs-org/bob-cli/commit/612f1f4f496ec89ffae3d385143e357dca0cc3a8) | docs(capture): document preview presentation boundary | [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) | 2026-12-02 16:06:11 EST |
| bob-mac-capture | [`bob-mac-capture@3cdae5a`](https://github.com/bobs-org/bob-mac-capture/commit/3cdae5a740a329df6b74cc0131fb2e82a03ffc79) | refactor(capture): isolate preview presentation state | [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) | 2026-12-02 16:06:49 EST |
| bob-cli | [`88a66f5`](https://github.com/bobs-org/bob-cli/commit/88a66f5a8ac5d62ab4fe2884ec6a17180920263c) | docs(capture): record completion\_state isolation runbook row | [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) | 2026-12-02 16:31:38 EST |
| bob-mac-capture | [`bob-mac-capture@2ddcd36`](https://github.com/bobs-org/bob-mac-capture/commit/2ddcd36d76ca50fa87dbdf13432fce4fb97681d1) | refactor(capture): isolate completion\_state ownership from panel projections | [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) | 2026-12-02 16:32:16 EST |
| bob-cli | [`781e826`](https://github.com/bobs-org/bob-cli/commit/781e8266736a17b371ab458fa21c3bbd0aac7dd7) | docs(capture): add presentation worker runbook guard | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 17:19:55 EST |
| bob-mac-capture | [`bob-mac-capture@45bbf53`](https://github.com/bobs-org/bob-mac-capture/commit/45bbf5325a5eb7c8387717f6e132009f9ee2d517) | feat(capture): prepare picker presentations off main actor | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 17:20:32 EST |
| bob-mac-capture | [`bob-mac-capture@fc7a993`](https://github.com/bobs-org/bob-mac-capture/commit/fc7a993abf8f57cad2e319056c5a90bba5be3d97) | fix(capture): repair picker worker Swift build | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 18:39:29 EST |
| bob-mac-capture | [`bob-mac-capture@3c0d0c5`](https://github.com/bobs-org/bob-mac-capture/commit/3c0d0c59ee99b32f84c192f3b5c6d4b62127c1f7) | test(capture): await prepared picker rows in panel tests | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 19:10:52 EST |
| bob-mac-capture | [`bob-mac-capture@63b25ee`](https://github.com/bobs-org/bob-mac-capture/commit/63b25ee778aeac8829b1f217c1396ba52eddbc76) | test(capture): await current picker and preview results | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 19:57:46 EST |
| bob-mac-capture | [`bob-mac-capture@618561e`](https://github.com/bobs-org/bob-mac-capture/commit/618561eb34c74aab9c188d436201eb14853bf1b2) | test(capture): await picker and trimmed preview publication | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 20:43:04 EST |
| bob-mac-capture | [`bob-mac-capture@2b1bc7a`](https://github.com/bobs-org/bob-mac-capture/commit/2b1bc7ac5a21a9902fb3f791d2ccd7ab474fb08a) | test(capture): await picker presentation in race-sensitive tests | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 21:34:11 EST |
| bob-mac-capture | [`bob-mac-capture@1a9631e`](https://github.com/bobs-org/bob-mac-capture/commit/1a9631e2eb8857de49bb52aefd06c6f7cb7bec8a) | test(capture): await picker and preview publication | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 22:17:58 EST |
| bob-cli | [`cf4425f`](https://github.com/bobs-org/bob-cli/commit/cf4425fb106d696d1f26e2590de203e014845306) | docs(capture): register picker-hold, gap-note, and pending-preview guards | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-02 23:48:45 EST |
| bob-mac-capture | [`bob-mac-capture@4276872`](https://github.com/bobs-org/bob-mac-capture/commit/4276872498b1a19d6c4db9cb0407eda167f08112) | feat(capture): hold picker rows and finish presentation isolation | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-02 23:49:31 EST |
| bob-mac-capture | [`bob-mac-capture@96de9cb`](https://github.com/bobs-org/bob-mac-capture/commit/96de9cbcf9c61347dd526eb25c72cb9f01765a75) | test(capture): await picker-hold values before XCTest asserts | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 00:03:08 EST |
| bob-mac-capture | [`bob-mac-capture@41cd037`](https://github.com/bobs-org/bob-mac-capture/commit/41cd0372afcf661033adecf6bf1b155b1593652d) | fix(capture): authorize preview picker filters before accept | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 00:37:02 EST |
| bob-mac-capture | [`bob-mac-capture@6834c33`](https://github.com/bobs-org/bob-mac-capture/commit/6834c339901e32b82a53af521449205209f1aa19) | fix(capture): keep flipped picker rows and drop stale rename previews | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 01:13:05 EST |
| bob-mac-capture | [`bob-mac-capture@84d1410`](https://github.com/bobs-org/bob-mac-capture/commit/84d1410c0ae24899c90429c66609f65d20ef4fd6) | test(capture): assert picker-hold cue before the worker barrier | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 01:41:18 EST |
| bob-cli--plans | [`bob-cli--plans@8a8d8e1`](https://github.com/bobs-org/bob-cli--plans/commit/8a8d8e1a5b0787c343263ec394edca87c936bf77) | chore(plans): mark capture\_main\_actor done | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 02:14:50 EST |
| bob-mac-capture | [`bob-mac-capture@5b326c4`](https://github.com/bobs-org/bob-mac-capture/commit/5b326c4f220851d6093fb7f5cc45c4fec6005349) | feat(capture): cache completion snapshots and lazy history | [bob-cli-t1.13](bob-cli-t1.13.md) | 2026-12-03 03:02:57 EST |
| bob-cli | [`5498b5f`](https://github.com/bobs-org/bob-cli/commit/5498b5f0118b2d69e6acfd535a2feda809a706fb) | docs(capture): freeze keystroke latency budgets and record latency decision | [bob-cli-t1.14](bob-cli-t1.14.md) | 2026-12-03 03:21:44 EST |
| bob-mac-capture | [`bob-mac-capture@6e1b063`](https://github.com/bobs-org/bob-mac-capture/commit/6e1b06387e63faaef8be24cfe6478742980880dd) | fix(capture): repair snapshot build and cancelled lane release | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 04:27:45 EST |
| bob-mac-capture | [`bob-mac-capture@65e97d2`](https://github.com/bobs-org/bob-mac-capture/commit/65e97d2a0f1ac716afe315d0fd5fb82ef4881c77) | fix(capture): return cached completion snapshot | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 04:41:36 EST |
| bob-cli | [`1157a30`](https://github.com/bobs-org/bob-cli/commit/1157a309c14da32d28fa49c36afd1bbfedcc56ba) | fix(capture): scope request caches and repair t1 sweep regressions | [bob-cli-t1.15.1](bob-cli-t1.15.1.md) | 2026-12-03 04:59:29 EST |
| bob-mac-capture | [`bob-mac-capture@73e49c0`](https://github.com/bobs-org/bob-mac-capture/commit/73e49c0a9c62e5eb711b75b413efd06693d838f9) | test(capture): align snapshot tests with picker presentation | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 05:08:56 EST |
| bob-mac-capture | [`bob-mac-capture@6228bd3`](https://github.com/bobs-org/bob-mac-capture/commit/6228bd32c3a985c81c8e7beb6a328d2d8df528a6) | fix(capture): request open-first for incomplete targets | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 06:51:33 EST |
| bob-mac-capture | [`bob-mac-capture@22e0d5e`](https://github.com/bobs-org/bob-mac-capture/commit/22e0d5e2906d88fee84d3d94502e5a8697c7da8b) | test(capture): align open-first assertions with presentation | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 07:40:26 EST |
| bob-cli | [`8426786`](https://github.com/bobs-org/bob-cli/commit/8426786c27a3d283be50fd4ef3c819f576c1b7d6) | docs(capture): record the Mac post-change acceptance and correct the latency evidence | [bob-cli-t1.15.3](bob-cli-t1.15.3.md) | 2026-12-03 08:53:24 EST |
| bob-cli | [`9cf8851`](https://github.com/bobs-org/bob-cli/commit/9cf8851d14e70b51a0d6575566a1f2131f85fa73) | docs(capture): label paint/settle rows CLI-only with app acceptance owed on bob-cli-tq | [bob-cli-t1.15](bob-cli-t1.15.md) | 2026-12-03 13:07:15 EST |
| bob-mac-capture | [`bob-mac-capture@6debe14`](https://github.com/bobs-org/bob-mac-capture/commit/6debe14d9f409494a015bcad4898baf75bcbd437) | fix(capture): epoch-aware snapshot invalidation and grammar-43 Go To probe | [bob-cli-t1.15](bob-cli-t1.15.md) | 2026-12-03 13:08:10 EST |
| bob-cli--plans | [`bob-cli--plans@4b026e5`](https://github.com/bobs-org/bob-cli--plans/commit/4b026e54451631a5fa9ee4430a1f2d398ac551cd) | chore(plans): mark capture-latency repair and panel epics done | [bob-cli-t1.15](bob-cli-t1.15.md) | 2026-12-03 13:08:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1j7--code][1] | Need epic context before noting the mac-hold ZStack preview overlap regression and its PreviewPane fix | 1 |
| read-by | [agent:bob-cli-sr.12][2] | Check whether t1 epic already records the clean-base clippy and lib-test failures | 1 |
| read-by | [agent:ha][3] | Check whether lint/test breakage on master is caused by this epic's phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j7.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.ha/README.md

<!-- sase:referenced-by:end -->
