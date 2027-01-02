# Bead: bob-cli-1c2 — Mac record-note alias tip test sometimes times out waiting for the record-ref tip

[Bead Pages](../README.md) / bob-cli-1c2

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bx--3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bx.md) · **Size:** large
**Created:** 2027-01-01 22:44:14 EST

## Description

`CaptureModifierAliasTests.testRecordNoteCommaRestoreAndA9StatesUseRealBobReplies` in `bob-mac-capture` sometimes times out on macOS CI during its final `tip` sub-case.

**What is known.** In run 53234877256, `waitUntil` at `Tests/BobMacCaptureTests/CaptureModifierAliasTests.swift:800` timed out (`Condition not met before timeout`, 13.041 s total test time) waiting for `tip.0.recordCompletionSurface == .recordRefList && tip.0.presentedAliasTip?.id == CaptureAliasLesson.recordRef` after typing `+` with `FAKE_BOB_RECORD_ASSIST=1` and `FAKE_BOB_CAPTURE_COMPLETE_DELAY_SECONDS=0.15`. Line 804 then reported `presentedAliasTip?.positionPhrase` as `nil` instead of `"on a record note"`. All earlier sub-cases in the same test method passed, and the sibling `testRecordNoteCommaRestoreWorksBeforeTheEmptyCompletionSettles` passed in 1.318 s immediately after.

**Cause: unknown.** Likely a slow `fake-bob` subprocess or completion/alias-tip timing race under CI load in `CapturePanelModel` / `CaptureModifierAliasTests`.

---

\## Flake report

- **Test:** `BobMacCaptureTests/CaptureModifierAliasTests.swift::testRecordNoteCommaRestoreAndA9StatesUseRealBobReplies`
- **Repro:** ``

Observed on macOS CI in `bob-mac-capture` while verifying unrelated pull-in reason-field focus changes (bob-cli-1bx): passed in run 53221966268 (2027-01-02) and failed in run 53234877256 (2027-01-02, Test 1/2, lines 800 and 804, 13.041 s). The only edits between the two runs touched `CapturePanelView.applyFocusRequest` (leaving `.editor` unchanged) and shard-2 `CapturePullInReasonFieldHostedTests.swift`. Not run serially on a Mac; observed fail rate is 1 in 2 CI runs here.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c2: Mac record-note alias tip test sometimes times out waiting for the record-ref tip [open]"]
```
