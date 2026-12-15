# Bead: bob-cli-3m — Mac shorthand test does not compile: CapturePreviewState.pending does not exist

[Bead Pages](../README.md) / bob-cli-3m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-3l.land` · **Size:** small
**Created:** 2026-10-02 16:07:38 EDT · **Closed:** 2026-10-04 06:31:19 EDT

## Description

Found by bob-cli-3l.land while verifying phase bob-cli-3l.2 (not proposed by that phase). Mac CI run 37057373509 on bob-mac-capture 68ed00db214eeac5b75716887f982d00cad397fa passes format lint and production Build, but the Test step fails compiling CapturePanelModelTests.swift:2024 because testCloseAliasPreviewSubmitsUntouchedDraft matches .pending on CapturePreviewState. Source defines only idle/loading/ready/failed. git blame attributes the failing line to aa1e73a8, before bob-cli-3l was created; 68ed00d leaves it unchanged. Pending close cards actually expose closePendingText/isClosePending with a ready trimmed preview, so repair the test to wait for that state and assert that submission stays disabled and the pending preview is correct; do not invent a production enum case. Use sase repo open bob-mac-capture, or gh:bobs-org/bob-mac-capture when the configured primary is absent, and read only its printed checkout. Verify the targeted model test and macOS SwiftPM suite. No current active epic owns this pre-epic shorthand test; bob-cli-1u is a closed Linux process-termination issue with a different cause.

---

\## CI failure

- **Node:** `bob-mac-capture/Tests/BobMacCaptureTests/CapturePanelModelTests.swift::testCloseAliasPreviewSubmitsUntouchedDraft`

Deterministic compiler error: the enum has no pending member. CI reports it at line 2024, and inspection plus git blame confirms the unchanged invalid reference from aa1e73a8. This is not a runtime timeout or intermittent assertion.

## Notes

[2026-10-04T10:31:19Z · 0w2--4] Fixed the invalid CapturePreviewState.pending test expectation and verified green macOS CI: https://github.com/bobs-org/bob-mac-capture/actions/runs/37195267624 (SHA 0040a64c97f4afa0d4c799ad3ae49d954b99ba16).

## +1 Evidence

> **+1** by `bob-cli-3u.land` · 2026-10-03 13:02:04 EDT
> **Observed since:** 2026-10-03 12:30:40 EDT
>
> Independently reproduced by bob-cli-3u.land on bob-mac-capture 680e17f (+ bob-cli-3u landing fixes) and on pre-epic 68ed00d: building the test targets on a macOS 26 / Swift 6.3.2 Command Line Tools Mac (XCTest replaced by a throwaway assertion stand-in so the suite could compile and run) still fails at Tests/BobMacCaptureTests/CapturePanelModelTests.swift:2024 'type CapturePreviewState has no member pending' inside testCloseAliasInvalidBlocksSubmissionAndClearsStaleCard. Impact: every push since aa1e73a (incl. bob-cli-3u's 680e17f, run 37134501063, and its landing commit) can never get past the CI Test step, so new Mac tests are never exercised by CI. With the line patched in scratch, that test still times out at lines 2015/2023, so the repair must rework the wait conditions as this bead describes, not just swap the enum case.

> **+1** by `bob-cli-41.land` · 2026-10-03 18:45:37 EDT
> **Observed since:** 2026-10-03 18:32:26 EDT
>
> Independent CI evidence from the bob-cli-41 landing. macOS 26 SwiftPM runs 37157187639 (e9b5f81, plus-picker feature) and 37158683771 (098e67e, plus-picker fixtures) both pass Lint and Build, then fail Test at Tests/BobMacCaptureTests/CapturePanelModelTests.swift:2024 because CapturePreviewState has no member pending (if case .pending = model.previewState). The new plus-picker tests never executed. Same line and cause as this bead's report on run 37057373509.

## References

- file:explicit:52cc64d1d2d6cc9d625ac888

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3m: Mac shorthand test does not compile: CapturePreviewState.pending does not exist [closed]"]
```

## Dependencies

- **Blocks:** [bob-cli-3x](../bob-cli-3x/README.md) ✓ · ⧖ 2026-10-03

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0w2--1][1] | Review the task resolved by the approved capture CI plan | 1 |
| read-by | [agent:0w2--3][1] | Confirm current state and close-note context after the CI fix | 1 |
| read-by | [agent:bob-cli-3u.land][2] | Need the candidate report for the Mac CapturePreviewState.pending compile error | 1 |
| read-by | [agent:bob-cli-41.3][3] | Need current status of CapturePreviewState.pending Mac CI blocker | 1 |
| read-by | [agent:bob-cli-41.land][4] | Need existing +1 evidence before corroborating the pending compile failure | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0w2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3u.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-41.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-41.land/README.md

<!-- sase:referenced-by:end -->
