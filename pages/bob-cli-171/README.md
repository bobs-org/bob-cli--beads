# Bead: bob-cli-171 — Mac Shift-Left selection test sometimes times out waiting for the draft to be parsed

[Bead Pages](../README.md) / bob-cli-171

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.land/README.md) · **Size:** large
**Created:** 2026-12-25 13:13:39 EST

## Description

The first wait, at line 55, needs capture-parse to answer for the draft '=#fo' within 10 s. The cause is not known; the test does not print what it saw. Printing plainDraft and latestParse on timeout would show whether the parse never ran or its reply was dropped.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureRangeSelectionHostedTests.swift::testShiftLeftExtendsRangeWithoutCollapse`
- **Repro:** ``

Hosted macOS CI only. Failed in 2 of 9 runs checked: master 51655993275 (a6bb21ca, 12.9 s) and master 51813417816 (a9de7354, 13.4 s), both 'Condition not met before timeout' at line 55. Passed in about 3 s in 51594005430, 51627622345, 51661521376, 51798807521, 51805182352, 51812883645, and in pre-commit run 51649659936, whose tree is identical to a6bb21ca. Not run serially.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-171: Mac Shift-Left selection test sometimes times out waiting for the draft to be parsed [open]"]
```
