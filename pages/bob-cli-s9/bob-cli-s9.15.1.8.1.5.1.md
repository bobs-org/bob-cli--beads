# Bead: bob-cli-s9.15.1.8.1.5.1 — Resolve viewport-probe rebuild mismatches

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1.5](bob-cli-s9.15.1.8.1.5.md) / bob-cli-s9.15.1.8.1.5.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Assignee:** `bob-cli-s9.15.1.8.1.5.1` · **Size:** medium
**Created:** 2026-12-03 06:55:53 EST
**Plan:** [202612/editor\_acceptance\_parity\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_parity_finish.md)

## Description

viewport-parity: make the real-Obsidian viewport probe report which field differs, classify its seven incremental-versus-rebuild mismatches, fix genuine renderer staleness in the owning renderer with focused tests, fix proven probe artifacts without weakening the comparison, and finish with a passing real-app run.

## Notes

[2026-12-03T13:11:08Z · bob-cli-s9.15.1.8.1.5.1] VIEWPORT-PARITY DIAGNOSIS (run bob-cli-s9.15.1.8.1.5.1, 2026-12-03). Bob: bob 0.6.0 from `cargo build` of bob-cli e8c5aa74 (BOB_BIN = <cargo target>/debug/bob), TMPDIR=/tmp/btmp, fixture date 2026-12-02, report schemaVersion 1, Tasks 8.6.0, Dataview 0.5.68 (LP pills on). Reports kept in /tmp/btmp, never committed.

Baseline for this run: clean bob-plugins 27bd635c (earlier runs of this phase landed 5fac0684 diagnostics + gcal mode-flip gate, 27bd635c bundle). switch-to-source-mode already matched. Six mismatches reproduced identically in 4 consecutive real-app runs; the new row diagnostics (index/tag/class delta/data-key sha256/label-digest flag, capped at 12) plus local-only raw dumps of the synthetic fixture classified them:

| Step | Differing field | Owner / class | Fix |
| daily-provider-families-visible, switch-back-to-long-note, return-to-live-preview-after-actions | requirement-child checkbox lacks data-tooltip-position (and aria-label/aria-readonly) live only | RENDERER STALENESS, bob-ledger-tools task-req marks (264-plugin-task-reqs.js). destroy() added the EditorView to taskReqDestroyedViews; CodeMirror setState (same-pane file switch) destroys/recreates plugin instances but keeps the view, so every later checkbox annotation pass for that editor was skipped until plugin reload. Predates the epic (fb30f8de, present at 52934af1). | Liveness now belongs to the plugin instance (this.destroyed + owner arg to taskReqScheduleCheckboxInputSync); WeakSet removed. Focused test 'requirement checkbox labels survive a same-view plugin swap from a file switch' in test-ledger-tools-task-tag-marks.cjs fails on old code, passes on new. Real-app A/B: final probe with only 264 reverted brings back exactly these 3 data-tooltip-position mismatches; with the fix they pass. |
| copy-chip-action | is-copied class + visible bob-copy-chip-tip (82 vs 81 rows) | PROBE ARTIFACT: success dwell COPY_CHIP_SUCCESS_MS=1200 and :hover-only tip; probe snapshotted ~0.8 s after clicking with the pointer still on the chip | copyChipAction observes is-copied appearing (MutationObserver), moves the pointer off the chip, waits for the dwell and tip to clear, fails if feedback never appeared; report actions.copyChip.feedback {copiedShown, settledBeforeComparison}. |
| switch-back-to-live-preview (line row 12) | task line text: raw [t:: 10m] live vs Dataview pill after reload | PROBE ARTIFACT (owner Dataview): probe flipped modes with bare view.setState; Obsidian's editor:toggle-source goes through leaf.setViewState -> workspace.onLayoutChange(), and Dataview's replaceInlineFieldsInLivePreview only rebuilds after Source mode on that layout-change effect | setMode now runs editor:toggle-source and requires >=1 layout-change (report modeProbe {gesture, layoutChanges}: 1 each way). |
| scroll-to-end, switch-back-to-live-preview, return-to-live-preview-after-actions (row 0) | editor-root label digest only | PROBE MEASUREMENT + OUTSIDE OWNER: the .cm-editor row (present via Bob's bob-property-card-owns-title editor attribute) labelled the first 240 chars of the whole editor text. Differences were CodeMirror's off-screen render margin (rendered from 146721 vs 146301; 0 vs 519) and Obsidian core LP hiding the H1 '# ' marker after focus arrived without a selection update (replace at 0-2 owned by Obsidian's view plugin; Bob title field range=null; a no-op selection dispatch reveals it) | SCOPED the snapshot: snapshotRowLabel() gives editor containers (.cm-content or its ancestors) no text label; they still compare tag/classes/data, and every Bob element inside keeps its own row and label. Unit test added. No classes stripped, no rows dropped, no per-step loosening. |

clientHeight: 0 explained: at 13e52c5f viewportAfter.clientHeight was read from editorState(), which never collected it (always 0). 5fac0684 measures cm.scrollDOM; it is the scrolling element (end of note: scrollHeight 69806 - clientHeight 722 = scrollTop 69084). switch-to-source-mode was fixed by the earlier run's gcal painter gate (dailyContextNeedsFullRender on LP/file flips, 5fac0684/27bd635c, test in test-ledger-tools-daily-context-incremental.cjs); it has matched in every run since. I did not A/B that one against the real toggle gesture.

Pre-commit real-app proof of the final code (plugin dirs uncommitted, run through a throwaway gate-disabled copy of the runner): runs 6b, 7, 8 all PASS 27/27, coverageFailures [], bobShim 473 calls / 0 unsupported. Gates on bob-plugins 62a19581 + changes: npm test pass 11131+44 / fail 0; npm run validate 12/12; build:check ok; bob plugins sync deployed bob-ledger-tools after the documented stash -> ff to 62a19581 -> clean sync -> restore (no -F). The clean committed-tree run is staged as a monitor after this commit.

Handoff for deploy-evidence (.4): validation.md's viewport section may mention that the probe toggles modes with editor:toggle-source, settles copy feedback before comparing, and gives editor containers no text label. Nothing it currently says became false.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.8.1.5.3](bob-cli-s9.15.1.8.1.5.3.md) ◐ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.1.md) | [bob-cli-s9.15.1.8.1.5.1](bob-cli-s9.15.1.8.1.5.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@5fac068`](https://github.com/bobs-org/bob-plugins/commit/5fac0684e7c3e21943dae7fac047cac45fc5dd65) | fix(editor): diagnose viewport rebuild parity | [bob-cli-s9.15.1.8.1.5.1](bob-cli-s9.15.1.8.1.5.1.md) | 2026-12-03 07:07:36 EST |
| bob-plugins | [`bob-plugins@27bd635`](https://github.com/bobs-org/bob-plugins/commit/27bd635c6ad2123bce4bbc799963a351bb7e4706) | fix(bob-ledger-tools): rebuild decorations on mode changes | [bob-cli-s9.15.1.8.1.5.1](bob-cli-s9.15.1.8.1.5.1.md) | 2026-12-03 07:13:29 EST |
| bob-plugins | [`bob-plugins@e1031d4`](https://github.com/bobs-org/bob-plugins/commit/e1031d4ccf8700b283b7539a46262b673a2805fc) | fix(editor): close viewport-probe rebuild parity gaps | [bob-cli-s9.15.1.8.1.5.1](bob-cli-s9.15.1.8.1.5.1.md) | 2026-12-03 08:12:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.1--1][1] | Need phase scope, design, and earlier work notes before continuing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.1.md

<!-- sase:referenced-by:end -->
