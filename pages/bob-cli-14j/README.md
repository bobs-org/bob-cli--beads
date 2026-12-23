# Bead: bob-cli-14j — Mac Capture submits a half-chosen route when Return is held through a slow type expansion

[Bead Pages](../README.md) / bob-cli-14j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 09:29:28 EST

## Description

Proposed by `bob-cli-133.1.6` (note #6). That epic did not cause it: the phase forced the same failure on plain master `8e0b92f7`.

**Root cause.** Return pressed while a type expansion is in flight is held. When the expansion applies, `resumeHeldTypeExpansionReturn` (`CapturePanelModel.swift`) waits for the expanded draft's analysis, then acts as Tab only while `typeExpansionReturnGraceActive` is still true. That window is about 350 ms from the expansion. If Bob's parse takes longer, the `else` branch calls `submit(...)`.

**Likely fix.** Decide at the moment the expansion applies that this key means Tab, and carry that decision, so a slow parse cannot turn it into a submit.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CapturePanelModel.swift resumeHeldTypeExpansionReturn`

`CaptureHomeRouteScopeHostedTests.testHeldReturnInFlightNeverSubmitsTheScopeToken`: delay the parse of the expanded draft by 0.5 s. It then fails 3 of 3 on plain master `8e0b92f7` and 3 of 3 with the phase's change, at the same line. Without the delay it failed once in a full hosted run, then passed 48 of 48 alone and 180 of 180 under load. The land agent read the code path and did not rerun it, since hosted tests need macOS.


When Bob is slow, a fast Return after typing a route captures the draft instead of finishing the route, so the task can land in the wrong place.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14j: Mac Capture submits a half-chosen route when Return is held through a slow type expansion [open]"]
```
