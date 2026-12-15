# Bead: bob-cli-9s — CapturePanelModelTests refuse-override retry records three capture argv instead of two on macOS CI

[Bead Pages](../README.md) / bob-cli-9s

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.11q.w0--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.11q.w0.md) · **Size:** large
**Created:** 2026-10-19 10:40:08 EDT · **Closed:** 2026-10-23 17:18:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4k][1] | same CapturePanelModelTests CI reds; 9s is a 75ms argv-count mismatch, 4k is the fakeBob live-preview timeout class |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4k/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). macOS CI Test on master b2f24d05042a551d441ebcb142aa4dc5d5d15b22 (run 39268390857) fails `CapturePanelModelTests.testOlderBobRetriesSubmitWithoutRefuseOverride` at CapturePanelModelTests.swift:3295: `XCTAssertEqual failed: ("3") is not equal to ("2")` in 0.075s.

The test submits `=` with `FAKE_BOB_REFUSE_OVERRIDE_FLAG_UNSUPPORTED=1` and expects exactly two `argv=capture` invocations: the first with `--refuse-override`, the retry without. The recorded log has three capture invocations instead.

This is not the fakeBob live-preview timeout class tracked by bob-cli-4k (those fail after ~5s with "Condition not met before timeout"). It is also not bob-cli-8e's template-area failures or bob-cli-7p's copy-card crash. No existing task names this node.

Found while inspecting HIGHLIGHTS-unify CI (plan:202610/refs_inspector_unified_highlights.md). The feature commit does not touch CapturePanelModel or fake-bob refuse-override handling.

https://github.com/bobs-org/bob-mac-capture/actions/runs/39268390857

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/CapturePanelModelTests.swift::testOlderBobRetriesSubmitWithoutRefuseOverride`

Failed in 0.075s with a deterministic invocation-count assertion (3 != 2) at CapturePanelModelTests.swift:3295, not a waitUntil timeout. The sibling testOlderBobSubBulletHasNoTaskBlocks passed 0.003s later in the same suite, so this is a refuse-override retry count mismatch rather than a hung fake-bob. Observed on b2f24d0 run 39268390857 after Lint and Build passed and the Test step compiled.

## Notes

[2026-10-23T21:18:01Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-mac-capture c81e00a. The test counts only `argv=capture --` lines (CapturePanelModelTests.swift:3291); the third line was a capture-parse/complete call, not a submit. testOlderBobRetriesSubmitWithoutRefuseOverride passes in 39998376587, 40011724496, and the latest 40022625780.

## +1 Evidence

> **+1** by `bob-cli-9v.land` · 2026-10-19 14:54:25 EDT
> **Observed since:** 2026-10-19 14:44:58 EDT
>
> Independent bob-cli-9v.land CI comparison: testOlderBobRetriesSubmitWithoutRefuseOverride still fails its invocation-count/flag assertions on 73d1106 run 39304814575, and on pre-epic 5fe90ea run 39283648975 (4 rather than 2 calls). Same retry-count defect; no reading-room changes to CapturePanelModel or fake-bob. Proposing bead: bob-cli-9v landing audit; no child proposal.
>
> **References:** file:explicit:172ae9fb0f75b6f6bb453599

## References

- file:explicit:172ae9fb0f75b6f6bb453599

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9s: CapturePanelModelTests refuse-override retry records three capture argv instead of two on macOS CI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.land][1] | Candidate duplicate for Mac CapturePanelModelTests failures on bob-mac-capture 6d41b2e | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander sweep: get the named test to verify in latest Mac CI | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
