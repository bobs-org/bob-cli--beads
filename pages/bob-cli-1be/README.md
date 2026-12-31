# Bead: bob-cli-1be — Mac SimilarTasksActionsTests.testFocusingStaleRowFiresOneImmediateLaneCall races fake-bob record write after synchronous focus

[Bead Pages](../README.md) / bob-cli-1be

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 22:30:24 EST

## Description

Proposed by `bob-cli-1ax.1.7` (Note #4) and verified in `bob-mac-capture` (`Tests/BobMacCaptureTests/SimilarTasksActionsTests.swift:253-259`) by `bob-cli-1ax.1.land`.

Root cause:
In `SimilarTasksActionsTests.testFocusingStaleRowFiresOneImmediateLaneCall` (`bob-mac-capture` `Tests/BobMacCaptureTests/SimilarTasksActionsTests.swift:253-259`):
1. `model.focusSimilarRow(number: 1)` sets `model.similarTasks.focusedRowID` synchronously on the main actor before the spawned `fake-bob capture-related` subprocess finishes (or even acquires `FAKE_BOB_RECORD_PATH.lock`).
2. Line 254 awaits `waitUntil { !model.similarTasks.pending || model.similarTasks.focusedRowID != nil }`. Because `model.similarTasks.focusedRowID != nil` is already `true`, `waitUntil` returns immediately on the first check without waiting for `!model.similarTasks.pending` or for `fake-bob` to record its invocation.
3. Only the fixed 200 ms `Task.sleep(nanoseconds: 200_000_000)` on line 255 remains for `fake-bob capture-related` to launch, contend with concurrent `capture-parse` / live-preview `fake-bob` processes for `FAKE_BOB_RECORD_PATH.lock`, and append `argv=capture-related`. Under hosted macOS CI load, 200 ms occasionally loses that race (`total == settledCount`, `1 < 2`).

Fix: wait in `waitUntil` until `!model.similarTasks.pending` and `recordURL` contains at least `settledCount + 1` occurrences of `"argv=capture-related"` (instead of short-circuiting on `focusedRowID != nil` + a fixed 200 ms sleep).

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/SimilarTasksActionsTests.swift::testFocusingStaleRowFiresOneImmediateLaneCall`
- **Repro:** `swift test --filter SimilarTasksActionsTests.testFocusingStaleRowFiresOneImmediateLaneCall`

Failed 1/3 runs across unchanged SimilarTasksActionsTests code on GitHub Actions macOS CI:
- FAIL: landed CI run 52841046594 attempt 1 on `bob-mac-capture` `a219a1d1cd613c97e0724709d66b4fe6a546e37f` (`SimilarTasksActionsTests.swift:258`: `XCTAssertGreaterThanOrEqual failed: ("1") is less than ("2")` in 0.531 s).
- PASS: pre-land CI run 52827732124 on identical `SimilarTasksActionsTests.swift` / `focusSimilarRow` code, and landed CI run 52846122380 on direct child `0da1bdfd9542bd92aaa60972ece6c981ea8eb41e` (neither touched `SimilarTasksActionsTests` or `focusSimilarRow`).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1be: Mac SimilarTasksActionsTests.testFocusingStaleRowFiresOneImmediateLaneCall races fake-bob record write after synchronous focus [open]"]
```
