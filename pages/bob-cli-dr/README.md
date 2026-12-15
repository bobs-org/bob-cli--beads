# Bead: bob-cli-dr — bob-mac-capture macOS CI: two unconfigured-theme caret-underline XCTests fail on every master run since 8b57693

[Bead Pages](../README.md) / bob-cli-dr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-dl.land` · **Size:** large
**Created:** 2026-10-28 13:43:55 EDT · **Closed:** 2026-10-28 16:45:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-dz][1] | dr restored the green macOS master signal at 2c3407d; c8c4366's test regression broke it again |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dz/README.md

<!-- sase:links:end -->

## Description

bob-mac-capture master macOS CI (job "macOS 26 SwiftPM", Test step) has failed on every push since 8b57693, with the same 4 assertion failures in two tests:

- `CapturePanelModelTests.testCaretLeavingUnconfiguredThemeUnderlinesAfterAnalysis` (CapturePanelModelTests.swift:6947/6950, "Condition not met before timeout" then XCTAssertTrue failed)
- `CaptureUnconfiguredThemeHostedTests.testTypingUnconfiguredThemeThenMovingCaretUnderlinesWithoutFreezing` (CaptureUnconfiguredThemeHostedTests.swift:56/59, same pair)

Runs: 40724077224 (8b57693 "stop selection-path repaint freezing on unconfigured themes"), 40728493998 (ebb798a "paint caret underline with the event-time caret", an attempted fix), 40729693701 (e5f6604, bob-cli-dl.7's cancel cue, whose own CaptureRelationCancelTests passed). All three report "Executed N tests, with 4 failures"; Bundle, launch smoke, and install steps are skipped, so master has no green macOS signal.

Found by the bob-cli-dl land agent while confirming bob-cli-dl.7's macOS CI (the bob-cli-dl.7 note #2 follow-up about the unreachable Mac). Not caused by bob-cli-dl: the failures precede e5f6604 and touch only the unconfigured-theme dashed underline from bob-cli-dk.4 / 8b57693. 8b57693 and ebb798a carry no SASE_BEAD trailer, and bob-cli-dk is closed.

---

\## CI failure

- **Node:** `BobMacCaptureTests.CapturePanelModelTests/testCaretLeavingUnconfiguredThemeUnderlinesAfterAnalysis; BobMacCaptureTests.CaptureUnconfiguredThemeHostedTests/testTypingUnconfiguredThemeThenMovingCaretUnderlinesWithoutFreezing`

Identical 4 failures (same tests, same lines, timeout then XCTAssertTrue) on three consecutive master runs 40724077224, 40728493998, 40729693701 across three different SHAs; an intervening fix attempt (ebb798a) did not change them.

## Notes

[2026-10-28T20:45:42Z · bob-cli-dw.land] Resolved by bob-mac-capture 2c3407d, verified by epic bob-cli-dw phase dw.3. paintHighlighting overwrites the theme range with an explicit empty NSUnderlineStyle and clears the underline color while the caret is in the name. macOS 26 SwiftPM master run 40746228778 (job 123020643000) on 2c3407d: SUCCESS, 3265 tests, 0 failures. Both testCaretLeavingUnconfiguredThemeUnderlinesAfterAnalysis and testTypingUnconfiguredThemeThenMovingCaretUnderlinesWithoutFreezing pass, and Bundle, signature, launch smoke, and install/reinstall all ran and passed. Lander confirmed 2c3407d is an ancestor of master c8c4366 via gh run list. On c8c4366 (run 40750655496) both caret tests still pass. Its single failure is the unrelated CaptureRelationPanelTests refused-cancel badge expectation introduced by c8c4366, now tracked as bob-cli-dz.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dr: bob-mac-capture macOS CI: two unconfigured-theme caret-underline XCTests fail on every master run since 8b57693 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dw.land][1] | Need task status and notes to close it with evidence for epic bob-cli-dw landing | 1 |
| read-by | [agent:bob-cli-ex.land--2][2] | Need the shape of a prior bob-mac-capture CI bead and related precedent | 1 |
| read-by | [agent:bob-cli-gb.4.1.1--3][3] | Compare the existing Mac unconfigured-theme completion failure with the CLI theme-completion tests that failed in just check | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ex.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gb.4.1.1.md

<!-- sase:referenced-by:end -->
