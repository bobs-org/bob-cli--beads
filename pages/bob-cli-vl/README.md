# Bead: bob-cli-vl — Run GUI-launched full reference scans at utility QoS

[Bead Pages](../README.md) / bob-cli-vl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-vf.land` · **Size:** medium
**Created:** 2026-12-07 08:13:17 EST

## Description

\## Feature proposal

Give GUI-launched full bob ref scans utility quality of service through the process-launch seam. BobProcessClient.swift creates Process without setting qualityOfService (5cdf1490, around line 2215). Thread a scoped launch policy from RefsFetching for panel full scans and xlib/old-bob full fallbacks; preserve capture keystroke lanes and selected-PDF behavior, non-cancelling writes, argv and timeouts. Add launch-policy tests and measure contention on the Mac. Proposed by bob-cli-vf.3 #3. Size medium: known launch seam and bounded caller selection.

Full-scan QoS was explicitly deferred by the vf plan; the inherited process policy predates vf and scoping did not create it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vl: Run GUI-launched full reference scans at utility QoS [ready]"]
```
