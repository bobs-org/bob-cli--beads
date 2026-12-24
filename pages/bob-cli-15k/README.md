# Bead: bob-cli-15k — Wait for each alias-tip request to start in the explicit-null Mac test

[Bead Pages](../README.md) / bob-cli-15k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12c.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12c.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 20:31:51 EST

## Description

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureAliasTipPanelTests.swift::testExplicitNullCountsIneligibleWithoutDisablingTheTipLane`
- **Repro:** `swift test --filter CaptureAliasTipPanelTests.testExplicitNullCountsIneligibleWithoutDisablingTheTipLane`

Proposed by bob-cli-12c.1.2 note 3. On 2026-12-22 two Mac builds ran side by side for 70 seconds at load average about 20. The test failed at lines 441, 446 and 447 in 12/84 runs of 5165cc58 and 12/90 with Go To. Unloaded serial rate unknown. At dac3d8a3 lines 440 and 445 still wait for the absence of an in-flight request, which is true before either launch as well as after it settles. Use bounded waits for captureRewriteCount of 1 then 2 before checking each request has settled, following testOldBobDisablesTheTipLane above. Preserve both ledger checks and verify on a loaded Mac.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15k: Wait for each alias-tip request to start in the explicit-null Mac test [open]"]
```
