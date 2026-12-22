# Bead: bob-cli-12x — Opening the Mac capture panel takes about 140 ms warm against its 60 ms budget

[Bead Pages](../README.md) / bob-cli-12x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129.1.land--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.1.land.md) · **Size:** large
**Created:** 2026-12-22 09:42:12 EST

## Description

Opening the capture panel misses its 60 ms p95 budget (`decisions:capture-keystrokes-have-latency-budgets`) on every build measured, before and after the Today walk work.

On 2026-12-22 three isolated release builds each showed the same saved agenda 40 times through the real `show()` path. `panel-order` p95 was 193 ms (`7381c60f`), 214 ms (`16cfba19`) and 218 ms (repaired), with p50 near 143 ms and no show under 60 ms. Load average was 13.7-22.5 on 8 cores. The installed app recorded 462-1888 ms over six shows the same morning. The runbook's 2026-12-02 baseline was 186-303 ms.

Lead, not a proven root cause: a partial CPU sample puts almost all main-thread time of `show()` in SwiftUI/AppKit layout, about 64% in `makeKeyAndOrderFront` and 35% in `layoutSubtreeIfNeeded`. The cached agenda measure is 0.01 ms at p50, and the agenda walk marks are not a visible cost.

bob-cli-12g and bob-cli-tq own the owner-assisted measurements. This task is the repair. Size large because the layout cause needs a design pass.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CapturePanelController.swift show()`

Show the capture panel about 40 times on the reference Mac, then run Scripts/capture-perf-report --last 10m panel-order. p95 is 190-220 ms.

Every capture opens late. Installed shows on a loaded Mac took 0.5-1.9 s.

## References

- file:explicit:216943c9efd40cc9a3801697

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12x: Opening the Mac capture panel takes about 140 ms warm against its 60 ms budget [open]"]
```
