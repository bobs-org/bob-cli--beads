# Bead: bob-cli-ao — CapturePanelSwitchHostedTests caret round-trip assertion fails on macOS CI (selection affinity differs)

[Bead Pages](../README.md) / bob-cli-ao

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ab.land` · **Size:** small
**Created:** 2026-10-21 14:09:56 EDT · **Closed:** 2026-10-23 17:18:37 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-a8][1] | Epic whose land closeout (b47f28b) added the failing hosted test while the Mac was offline |
| related | [bead:bob-cli-ag][2] | Sibling baseline macOS CI failure keeping the same Test step red |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a8/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ag/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). Proposing bead: bob-cli-ab landing audit (not a child
proposal); the defect is not caused by bob-cli-ab.

`CapturePanelSwitchHostedTests.testSwitchAwayAndBackPreservesDraftCaretTemplateAndError`
fails at `Tests/BobMacCaptureTests/CapturePanelSwitchHostedTests.swift:69` on every
macOS 26 CI run since it was added by b47f28b ("test(mac-capture): close out
panel-switch verification", the bob-cli-a8 land closeout, which ran with the Mac
offline so hosted tests were never run before landing).

Failure (identical in each run):

    XCTAssertEqual failed: ("AttributedTextSelection(... insertionPoint(Index(_value: 10[utf8], ...)),
    typingAttributes: .implicit, affinity: .upstream)") is not equal to
    ("AttributedTextSelection(... insertionPoint(Index(_value: 10[utf8]C, ...)),
    typingAttributes: .implicit, affinity: .automatic)")

The caret offset round-trips correctly (UTF-8 index 10 both sides); the assertion
compares the whole SwiftUI `AttributedTextSelection`, whose `affinity` (upstream vs
automatic) and index-character flag differ after the switch-away/back round trip.
Likely fix: assert the restored caret offset (and selection range) rather than
structural equality of `AttributedTextSelection`, or normalize affinity before
comparing; confirm on macOS CI that the production restore path really puts the caret
at offset 10. Do not weaken the draft/template/error preservation checks.

Runs: 39515287077 (b47f28b), 39530493888 (3653661), 39617467830 (d73d943).
Related but distinct baseline Mac failures: bob-cli-ad, bob-cli-ae, bob-cli-af,
bob-cli-ag (different tests, root causes).

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/CapturePanelSwitchHostedTests.swift::testSwitchAwayAndBackPreservesDraftCaretTemplateAndError`

Identical assertion failure at line 69 on three consecutive macOS 26 CI runs across different trees (39515287077 at b47f28b, 39530493888 at 3653661, 39617467830 at d73d943); no passing run has been observed since the test was added.

## Notes

[2026-10-23T21:18:37Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-mac-capture 8674946 (the caret test checks collapsedSelectionUTF8Offset() == 10). CapturePanelSwitchHostedTests testSwitchAwayAndBackPreservesDraftCaretTemplateAndError passes in Mac CI 39998376587, 40011724496, and the latest 40022625780.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ao: CapturePanelSwitchHostedTests caret round-trip assertion fails on macOS CI (selection affinity differs) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
