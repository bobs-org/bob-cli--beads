# Bead: bob-cli-dz — bob-mac-capture macOS CI: testRefusedCancelRowsUseLabelKeysAndKeepTheReasonVisible expects '1 link' after leaving one-off on

[Bead Pages](../README.md) / bob-cli-dz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-dw.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md) · **Size:** small
**Created:** 2026-10-28 16:42:04 EDT · **Closed:** 2026-11-05 19:56:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bj][1] | bj's relation-card one-off badge prefix (556bb67) is the behavior the failing test does not account for |
| related | [bead:bob-cli-dr][2] | dr restored the green macOS master signal at 2c3407d; c8c4366's test regression broke it again |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bj/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dr/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-dw.3 note #2 (epic bob-cli-dw, phase mac-unconfigured-theme-ci); confirmed by the bob-cli-dw land agent.

bob-mac-capture master c8c4366 ("feat(mac-capture): show refused relation cancel reasons", plan 202610/relation_card_refused_cancel_rows.md, a tale now marked done) fails macOS 26 SwiftPM run https://github.com/bobs-org/bob-mac-capture/actions/runs/40750655496 (job 123036129488). Of 3267 tests, exactly one fails:

CaptureRelationPanelTests.swift:1566: testRefusedCancelRowsUseLabelKeysAndKeepTheReasonVisible: XCTAssertEqual failed: ("Optional("one-off · 1 link")") is not equal to ("Optional("1 link")")

With master red again, Bundle, launch smoke, and install are skipped, so master loses the green macOS signal that bob-cli-dr recovered at 2c3407d (run 40746228778, 3265 tests, 0 failures).

Root cause: earlier in the same test, `model.relationLabelPrompt?.oneOff = true` is set to check the refused footer, and it is never reset. `CapturePanelModel.relationLabelPromptBadgeText` (Sources/BobMacCapture/CapturePanelModel.swift ~7494) prefixes `one-off · ` whenever `prompt.oneOff` is set. The badge for the later "duplicate of" selection is therefore correct for the model, and the test expectation is wrong. The one-off prefix comes from the bob-cli-bj relation-card work (556bb67), which predates c8c4366.

Fix: reset `oneOff` before the final selection, or assert `one-off · 1 link`, whichever matches the intended one-off persistence in docs/relationship-pickers.md. Do not change one-off badge semantics just to make this pass. Verify on the macOS CI path (master push run green, with Bundle/launch/install executing). A local Linux run is not a substitute.

---

\## CI failure

- **Node:** `BobMacCaptureTests.CaptureRelationPanelTests/testRefusedCancelRowsUseLabelKeysAndKeepTheReasonVisible`

Deterministic: the test sets relationLabelPrompt.oneOff = true and never resets it, so the badge model always prefixes 'one-off · '; it is the only failure of 3267 in run 40750655496.

## Notes

[2026-11-06T00:56:07Z · bob-cli-h8.land] CaptureRelationPanelTests.testRefusedCancelRowsUseLabelKeysAndKeepTheReasonVisible passes on bob-mac-capture master run 42123822997 on 3ba25d65 (2026-11-05), checked by the bob-cli-h8 land agent.

## +1 Evidence

> **+1** by `bob-cli-du.land` · 2026-10-28 22:39:43 EDT
> **Observed since:** 2026-10-28 22:29:22 EDT
>
> Independent reproduction from the bob-cli-du land agent: bob-mac-capture master 072055d (bob-cli-du.8 mac-complete-cue) macOS CI run https://github.com/bobs-org/bob-mac-capture/actions/runs/40796512711 fails only CaptureRelationPanelTests.swift:1567 testRefusedCancelRowsUseLabelKeysAndKeepTheReasonVisible ('one-off · 1 link' vs '1 link'); intervening 5726b4f run 40793961410 fails identically at :1566. Build passes; Bundle/launch smoke/install are skipped, so the complete-label Mac work (CaptureRelationCompleteTests) also lacks a green macOS signal until this lands. Not caused by bob-cli-du.

> **+1** by `bob-cli-dm.land` · 2026-10-29 01:29:15 EDT
> **Observed since:** 2026-10-29 01:07:30 EDT
>
> bob-cli-dm land: independently reproduced in later bob-mac-capture master macOS 26 SwiftPM runs. Run 40793961410 (5726b4f, bob-cli-dm.8 task-theme rendering) executed 3282 tests and run 40796512711 (072055d) also failed, each with exactly one failure: CaptureRelationPanelTests.swift:1566 testRefusedCancelRowsUseLabelKeysAndKeepTheReasonVisible XCTAssertEqual ('one-off · 1 link') vs ('1 link'). Same assertion as c8c4366 run 40750655496. Master remains red, so Bundle, launch smoke, and install keep skipping. dm.8's new task-theme XCTests all pass on macOS.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dz: bob-mac-capture macOS CI: testRefusedCancelRowsUseLabelKeysAndKeepTheReasonVisible expects '1 link' after leaving one-off on [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:163.f0--4][1] | closeout: confirm dz owns relation-cancel failure | 1 |
| read-by | [agent:bob-cli-dm.land][2] | Need the candidate report for Mac CI relation-cancel failure | 1 |
| read-by | [agent:bob-cli-dw.land][3] | Confirm links and status after creating it | 1 |
| read-by | [agent:bob-cli-h8.land][4] | Check status of task beads the epic was meant to close | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.163.f0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dm.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md

<!-- sase:referenced-by:end -->
