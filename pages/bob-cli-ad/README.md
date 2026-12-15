# Bead: bob-cli-ad — CaptureTemplateStartTests.testTypingThirdAtStartsTemplateAndClosesBareAtAtCompletion times out on macOS

[Bead Pages](../README.md) / bob-cli-ad

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-a8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a8.land.md) · **Size:** large
**Created:** 2026-10-20 19:06:00 EDT · **Closed:** 2026-10-23 17:18:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8e][1] | Different template-start node in the same red Mac CI baseline; avoid conflating the older template failures |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8e/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture. Proposing bead: bob-cli-a8 landing audit (not a child proposal). The test times out at line 122 waiting for completionVisible on the @@ draft and fails templateStartHintVisible at line 123 before typing the third @. This test was added by ad85b85 before the epic; the cause needs investigation in bare-@@ completion / fixture routing. Reproduces in macOS 26 CI runs 39499997621 (pre-epic 785508c), 39505351980 (e99cec6), and 39511067813 (1d5735a), with the same timeout and assertion. Root cause is unconfirmed, so size large allows planning. Fix the production or test defect without weakening the intended third-@ rewrite coverage. It is distinct from bob-cli-8e, which tracks older CaptureTemplatePresentationTests and header/newline failures, and from active bob-cli-8b's shelf changes: ad85b85 independently introduced this new gesture and test after that epic's code. Evidence artifact contains exact diagnostics and run URLs.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/CaptureTemplateStartTests.swift::testTypingThirdAtStartsTemplateAndClosesBareAtAtCompletion`

Identical failure on three consecutive observed states: pre-epic 785508c (run 39499997621), e99cec6 (39505351980), and 1d5735a (39511067813). No passing rerun observed.

## Notes

[2026-10-23T21:18:08Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-mac-capture 8674946 (fake-bob returns real capture-parse output for a bare @ draft). testTypingThirdAtStartsTemplateAndClosesBareAtAtCompletion passes in Mac CI 39998376587, 40011724496, and the latest 40022625780.

## References

- file:explicit:78b480232df324bc6ff25313

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ad: CaptureTemplateStartTests.testTypingThirdAtStartsTemplateAndClosesBareAtAtCompletion times out on macOS [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
