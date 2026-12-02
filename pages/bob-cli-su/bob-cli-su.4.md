# Bead: bob-cli-su.4 — Mac applies auto\_apply, peels on Backspace, and guards Return

[Bead Pages](../README.md) / [bob-cli-su](README.md) / bob-cli-su.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.4` · **Size:** medium
**Created:** 2026-12-01 14:58:17 EST · **Closed:** 2026-12-01 19:32:41 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

## Description

mac-apply-peel: in bob-mac-capture, decode `auto_apply` and `accelerator`. Apply the expansion only after a single typed character, when draft, caret, and generation match, as its own undo group. Arm a one-shot Backspace peel that reopens completion, keep ⌘Z literal, hold Return until the in-flight expansion resolves, and gate on exact-SHA macOS CI.

## Notes

[2026-12-02T00:32:30Z · bob-cli-su.4] Handoff for mac-arm-keys (bob-cli-su.5): CapturePanelModel.typeExpansionArm (TypeExpansionArm in CapturePanelController.swift) stores the expanded draft/caret (UTF-16), lead, overtype, context, and appliedAt (ProcessInfo.systemUptime, the NSEvent.timestamp clock). A Return pressed while the typed key analysis is in flight is held by CapturePanelController.holdSubmitKeyForTypeExpansionIfNeeded and resumed in CapturePanelModel.resumeHeldTypeExpansionReturn; its expansion branch currently submits the expanded draft — that is where the 350 ms return_grace (armed Tab) hooks in, alongside a live-arm check before .submit routing. Hosted tests: Tests/BobMacCaptureTests/CaptureTypeExpansionHostedTests.swift with FAKE_BOB_TYPE_EXPANSION=1 fake-bob fixtures.

[2026-12-02T00:32:41Z · bob-cli-su.4] bob-mac-capture: decodes auto_apply/accelerator (CaptureCore CaptureCompletionAutoApply + CaptureTypeExpansionPlan); applies the expansion only after one live typed key at a collapsed caret when draft, completion snapshot, caret, and analysis generation match, as its own native undo step; zero debounce when Bob last answered task_type/pomodoro_start_name/pomodoro_past_name; one-shot Backspace peel reopens the menu; Cmd-Z restores the literal; both suppress re-expansion; Return held while the typed-key analysis is in flight submits the expanded draft, never the unexpanded one. Fixtures regenerated from bob master (e440758a+) via generate-task-type-fixtures.sh incl. FIX/FIXUP auto_apply cases. Verified: swift test on Linux (3001 portable tests), mac typecheck-tests, docs-check, docs-test, and Scripts/macos-ci-check green on the exact final tree (run 46775561886; 11 hosted + 11 CaptureCore new tests pass). On-device keystroke latency unmeasured; signpost capture-type-expansion logs typed-key-to-apply latency.

## Dependencies

- **Depends on:** [bob-cli-su.2](bob-cli-su.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-su.5](bob-cli-su.5.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-su.4.md) | [bob-cli-su.4](bob-cli-su.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@e745a3e`](https://github.com/bobs-org/bob-mac-capture/commit/e745a3e955da771015db54bf8708cc14076e6a14) | feat(capture): apply unique-prefix type expansion in the Mac panel | [bob-cli-su.4](bob-cli-su.4.md) | 2026-12-01 19:33:43 EST |
| bob-mac-capture | [`bob-mac-capture@167675c`](https://github.com/bobs-org/bob-mac-capture/commit/167675c795539200c6aac91b2f94bf14bd32a75d) | test(capture): stop the Command-Z expansion test popping an empty undo group | [bob-cli-su.4](bob-cli-su.4.md) | 2026-12-01 20:27:42 EST |
