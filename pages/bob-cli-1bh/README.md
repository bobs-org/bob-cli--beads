# Bead: bob-cli-1bh — Mac blank-draft slash test counts Bob's rewrite calls after a fixed 200 ms sleep

[Bead Pages](../README.md) / bob-cli-1bh

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 06:45:09 EST

## Description

`testBlankDraftSlashAsksOldBobAndStaysLiteralWithoutAPicker` sleeps a fixed 200 ms after the `/`
parse arrives, then counts `capture-rewrite` calls in the fake-bob record. On a loaded runner the
fake process has not written its record line yet, so the count is 0 instead of 1.

Proposed by bob-cli-1ar.1.2 (note #2) and triaged by the bob-cli-1ar.1 land agent. The test on
master aff4a3d8 still has the sleep.

bob-cli-jc was the same mistake in two sibling tests. Commit 1e0a344e replaced their sleeps with
`waitUntil { !model.rewriteInFlightForTesting }`. This newer test needs the same wait, or
`rewriteWasForwarded`, which already exists in this file. Keep the literal-text and no-picker
assertions, and do not change production code.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureSeparatorToggleTests.swift::testBlankDraftSlashAsksOldBobAndStaysLiteralWithoutAPicker`
- **Repro:** ``

Hosted macOS run 52779211261 (2026-12-30) saw 0 recorded rewrites instead of 1 at line 2112; the literal-text and picker assertions passed. The base commit 024170fd passed in run 52730163094, and later master runs through 52946876133 (aff4a3d8) passed it. One failure seen; not run serially.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bh: Mac blank-draft slash test counts Bob's rewrite calls after a fixed 200 ms sleep [open]"]
```
