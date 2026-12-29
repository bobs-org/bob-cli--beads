# Bead: bob-cli-19k.1.5 — The Command-semicolon strip, fixes, and Learn

[Bead Pages](../README.md) / [bob-cli-19k.1](bob-cli-19k.1.md) / bob-cli-19k.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.5` · **Size:** medium
**Created:** 2026-12-28 11:37:01 EST · **Closed:** 2026-12-28 20:59:03 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

## Description

strip: in bob-mac-capture, add the one-row strip that fixes the nearest typo as one undo step and can learn a word or take that back.

## Notes

[2026-12-28T22:59:48Z · bob-cli-19k.1.5] Implemented in bob-mac-capture (uncommitted until macOS CI is green): CaptureSpellingStrip (CaptureCore), CaptureSpellingStripView, spellingStripKey in CaptureKeyCommandRouter, open/wait/wash/fix/learn in CapturePanelModel, held-key swallowing in CapturePanelController, docs/spelling.md plus "Spelling keys" in docs/keyboard.md. Verified so far: just portable-check (4,144 tests, 0 failures, 2 skipped), docs-check, Mac scratch bundle and typecheck-tests, and a Mac render of the strip in light and dark against Figure 1. Router and live-editor tests run only in macOS CI, which is pending. Choices the plan left open: 1-3 without such a fix do nothing instead of typing; after Learn, Return closes the row and captures as normal; a narrow row always keeps the selected fix.

[2026-12-28T22:59:54Z · bob-cli-19k.1.5] PROPOSED FOLLOW-UP: Similar tasks strip may ignore real arrow keys — similarFocusedCommand in CaptureKeyCommandRouter needs modifiers.isEmpty for the arrows, but AppKit sets .numericPad and .function on physical arrow keys, and SimilarTasksRouterTests sends arrows without those flags. Found by reading the code; not tried in the running app.

[2026-12-28T23:51:01Z · bob-cli-19k.1.5--1] First macOS CI run 52404245272 failed only at Build: Swift 6.3.3 rejected the non-escaping closure of waitUntil in CaptureSpellingHostedTestCase.swift ("escaping local function captures non-escaping value"); the Mac has 6.3.2 and accepts it. Fixed by making the closure @escaping. Rechecked: portable-check 4,144 tests, 0 failures, 2 skipped; docs-check; Mac typecheck-tests; full Mac -emit-sil compile of BobMacCaptureTests. Second macOS CI run pending.

[2026-12-29T01:59:03Z · bob-cli-19k.1.5--3] Landed in bob-mac-capture as b155956ae2489805cc36564279bb45f323642d57 on master, "feat(capture): fix typos from a Command-semicolon strip". Scripts/macos-ci-check --landed passed by verified file match: tree d418454d is the one green run 52411951734 tested before landing. That run: all 7,804 discovered macOS tests ran once (shard 1: 1,127; shard 2: 6,677), 0 failures, 2 skipped in shard 2 (shard 1 skips not checked). Portable suite: 4,144 tests, 0 failures, 2 skipped. The master run for the commit itself, 52428653010, was still in progress at close (scripts job green, macos job running); it alone checks the landed bundle stamp. Nobody has tried the strip by hand in the running app. The follow-up proposed in note 2 (similar tasks strip and real arrow keys) is still open and unconfirmed.

## Dependencies

- **Depends on:** [bob-cli-19k.1.4](bob-cli-19k.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19k.1.6](bob-cli-19k.1.6.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.5.md) | [bob-cli-19k.1.5](bob-cli-19k.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@b155956`](https://github.com/bobs-org/bob-mac-capture/commit/b155956ae2489805cc36564279bb45f323642d57) | feat(capture): fix typos from a Command-semicolon strip | [bob-cli-19k.1.5](bob-cli-19k.1.5.md) | 2026-12-28 20:53:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19k.1.5--2][1] | Review bead changes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.5.md

<!-- sase:referenced-by:end -->
