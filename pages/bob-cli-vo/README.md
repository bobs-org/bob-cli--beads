# Bead: bob-cli-vo — SnoozeWakeHUD hover countdown test flakes against wall-clock timing

[Bead Pages](../README.md) / bob-cli-vo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-vf.land` · **Size:** small
**Created:** 2026-12-07 08:18:19 EST

## Description

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/SnoozeWakeHUDTests.swift::testHUDHoverPausesCountdownAndResumesWithoutRestarting`
- **Repro:** `Run bob-mac-capture macOS CI Test on 5cdf14906decf583bc3c9837dd0c1b52bc069ce8; inspect run 47815776517 attempt 2`

Proposed by bob-cli-vf.3 note #7. Exact-SHA run 47815776517 attempt 2 built successfully but this test failed at line 126: 11.715466976165771 is not less than 11.7 after a 700ms sleep. The identical-tree macos-ci-check snapshot 9263ec46/run 47815973913 passed the suite (vf.3 notes #5-6), and attempt 1 failed only the separate completion-lane node, so the HUD node is intermittent on unchanged source. Serial local reproduction is unverified (Apollo has no AppKit). Source at 5cdf1490 uses 700/800/700ms Task.sleep around real HUD timer ticks; replace the fixed wall-clock sampling with a deterministic injected clock/timer or bounded progress assertions while still proving pause and resume without restart. Size small: one timing-test seam; do not loosen the product countdown semantics. Failure log excerpt is attached. Neither test file nor HUD implementation changed in vf.3.

## References

- file:explicit:e81a3826873d5d901389e232

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vo: SnoozeWakeHUD hover countdown test flakes against wall-clock timing [ready]"]
```
