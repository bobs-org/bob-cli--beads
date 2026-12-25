# Bead: bob-cli-172 — Mac record panel test sometimes times out before the missing-Status refusal appears

[Bead Pages](../README.md) / bob-cli-172

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.land/README.md) · **Size:** large
**Created:** 2026-12-25 13:13:55 EST

## Description

The timeout is at line 533. The cause is not known. Printing statusText and recordAssistAvailable on timeout would show which wait ran out.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureRecordPanelTests.swift::testReturnOnMissingStatusRefusesThenInformationalStatusClearsTheFlag`
- **Repro:** ``

Hosted macOS CI only. Failed in 1 of 8 runs checked: master 51813417816 (a9de7354), 5.35 s, 'Condition not met before timeout'. That commit only changes the walk mark's color. Pre-commit run 51805182352 has the same tree 74fe96b2 and passed it in 0.28 s. It also passed in about 0.2 to 0.35 s in 51594005430, 51627622345, 51655993275, 51661521376, 51798807521 and 51812883645. Not run serially.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-172: Mac record panel test sometimes times out before the missing-Status refusal appears [open]"]
```
