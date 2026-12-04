# Bead: bob-cli-s9.15.1.8.1.5.1 — Resolve viewport-probe rebuild mismatches

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1.5](bob-cli-s9.15.1.8.1.5.md) / bob-cli-s9.15.1.8.1.5.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Assignee:** `bob-cli-s9.15.1.8.1.5.1` · **Size:** medium
**Created:** 2026-12-03 06:55:53 EST · **Closed:** 2026-12-03 08:19:24 EST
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

[2026-12-03T13:19:12Z · bob-cli-s9.15.1.8.1.5.1--1] VIEWPORT-PARITY FINAL EVIDENCE

Two consecutive real-Obsidian viewport probe runs on the clean committed tree (monitor 7py9a6pcq1rg, script exit 0, 2026-12-03 13:14Z and 13:15Z). The mismatch classification and fixes are in the earlier note on this bead and are not repeated here.

- bob-plugins source: e1031d4ccf8700b283b7539a46262b673a2805fc ("fix(editor): close viewport-probe rebuild parity gaps", on top of 62a19581). The linked checkout's git status was clean. provenance.cleanPluginSource=true, sourceTreeSha256 eb53cf7fdbd3240ae43c45eacc9357d0eeaf4fd60cd25e18a87d7a1f55ee0544, the same in both runs.
- bob-cli: e8c5aa74eaff0d893f3283f0b0f3e5dd3fa91a31. BOB_BIN: bob 0.6.0.
- Report schemaVersion: 1. pass=true and failures (coverage) [] in both runs.
- Builds, identical across runs: bob-ledger-tools 1.187.1, mainSha256 0de6b644864ea1c2f6d1074abf5058acfbb3c85a3945064f3048bd8073bb3e8c. bob-chips 0.16.0, mainSha256 4448e144b25b32f1f73a178a923331e0a1586af111bf17be270f623087a91b7f.
- modeProbe: toSource {gesture editor:toggle-source, layoutChanges 1} and toLivePreview {gesture editor:toggle-source, layoutChanges 1}.
- copyChip: copied=true, 26 chars, view live-preview, feedback {copiedShown true, settledBeforeComparison true}.
- bobShim: 473 calls, 0 unsupported (both runs).

Per-step outcome. All 27 rebuild comparisons matched in both runs:

| # | Step | Run 1 | Run 2 |
|---|------|-------|-------|
| 1 | initial-live-preview | match | match |
| 2 | canonical-bank-row-visible | match | match |
| 3 | daily-provider-families-visible | match | match |
| 4 | scroll-to-end | match | match |
| 5 | scroll-back-to-start | match | match |
| 6 | fold-heading | match | match |
| 7 | unfold-heading | match | match |
| 8 | fold-list-block | match | match |
| 9 | unfold-list-block | match | match |
| 10 | insert-newline-above-viewport | match | match |
| 11 | delete-newline-above-viewport | match | match |
| 12 | undo-redo-edit | match | match |
| 13 | undo | match | match |
| 14 | redo | match | match |
| 15 | undo-restore | match | match |
| 16 | switch-to-source-mode | match | match |
| 17 | switch-back-to-live-preview | match | match |
| 18 | multiple-nonempty-selections-enter-tokens | match | match |
| 19 | multiple-selections-leave-tokens | match | match |
| 20 | switch-to-cross-note-target | match | match |
| 21 | switch-back-to-long-note | match | match |
| 22 | cross-note-metadata-only-refresh | match | match |
| 23 | shared-clock-time-only-refresh | match | match |
| 24 | disable-and-reenable-ledger-tools-and-chips | match | match |
| 25 | copy-chip-action | match | match |
| 26 | dependency-chip-opens-target | match | match |
| 27 | return-to-live-preview-after-actions | match | match |

The sanitized reports and logs were kept locally in /tmp/btmp (vp-final-1.json, vp-final-2.json) and were not committed.

[2026-12-03T13:19:24Z · bob-cli-s9.15.1.8.1.5.1--1] The real-Obsidian editor viewport probe passed twice in a row on the clean committed bob-plugins tree e1031d4c (cleanPluginSource true), with bob-cli e8c5aa74 and bob 0.6.0. Each run matched all 27 rebuild comparisons, with no coverage failures and 473 Bob shim calls, 0 unsupported. Builds: bob-ledger-tools 1.187.1 and bob-chips 0.16.0, with identical main.js hashes in both runs. Every mode flip used editor:toggle-source and fired one layout change, and copy-chip feedback appeared and cleared before comparison. Of the six mismatches from the start of this phase, one was a real renderer bug and the rest were probe artifacts. The bug: requirement-checkbox labels went stale after a same-view plugin swap in 264-plugin-task-reqs.js. It is fixed and has a regression test, and an A/B rerun with only that file reverted brought back exactly its three mismatches. The probe artifacts were copy-chip feedback timing, the mode-flip gesture, and the editor-root text label. They were fixed in the probe without loosening any Bob row comparison. Gates on the fix: npm test 11131+44 pass / 0 fail, validate 12/12, build:check ok, and bob plugins sync deployed it. Full classification and per-step evidence are in this bead's notes.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.8.1.5.3](bob-cli-s9.15.1.8.1.5.3.md) ✓ · ⧖ 2026-12-03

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
| read-by | [agent:bob-cli-s9.15.1.8.1.5.4][2] | Need prior phase evidence tables and refs for acceptance summary | 2 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md

<!-- sase:referenced-by:end -->
