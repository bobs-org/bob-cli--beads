# Bead: bob-cli-19k.1.1 — Drafts stay as typed, and editor underlines really show

[Bead Pages](../README.md) / [bob-cli-19k.1](bob-cli-19k.1.md) / bob-cli-19k.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.1` · **Size:** medium
**Created:** 2026-12-28 11:37:00 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

## Description

underlines: in bob-mac-capture, turn off macOS rewriting in the draft editor and move every editor underline to the SwiftUI type that is actually drawn and cleared.

## Notes

[2026-12-28T17:05:50Z · bob-cli-19k.1.1] Implemented in bob-mac-capture: CaptureEditorUnderline owns every editor underline (SwiftUI Text.LineStyle, cleared with nil); autocorrect, text replacement, continuous spelling and grammar off; SASE diagnostics dash-dot. Verified: portable-check, Mac scratch bundle + typecheck-tests, docs-check, and an off-screen Mac probe showing patterns/colors reach the NSTextView and clear, with correction flags still off after typing. Next: Scripts/macos-ci-check, commit, --landed, then close. Note for later Mac phases: docs/capture-panel.md is at its 6000-word docs budget; trim before adding.

[2026-12-28T18:43:25Z · bob-cli-19k.1.1--1] PROPOSED FOLLOW-UP: Flaky Mac test CaptureNamedTemplateShelfTests.testLetterFillsInTheDraftAsTextAndReturnCapturesIt — line 56 sometimes finds a capture-complete call after a named template fills the draft and Return captures it ("a menu of notes would take the Return that captures"). Not caused by this phase: it failed on clean master in bob-mac-capture CI runs 52197769381 (7eeaa765) and 52299630108 (16060aa9), then on this phase's pre-landing run 52344137216, where it was the only failure in 6604 tests. Other pre-landing runs passed. The test came from bob-cli-18s.1.4 (03469d57). Cause not investigated; check whether it is only test timing or a real race that opens the menu. It keeps master CI red off and on.

## Dependencies

- **Blocks:** [bob-cli-19k.1.4](bob-cli-19k.1.4.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.1.md) | [bob-cli-19k.1.1](bob-cli-19k.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@1844618`](https://github.com/bobs-org/bob-mac-capture/commit/1844618201c7276325c1efbfdaa14ae922848de5) | fix(capture): draw and clear every editor underline and stop macOS rewriting drafts | [bob-cli-19k.1.1](bob-cli-19k.1.1.md) | 2026-12-28 13:45:30 EST |
