# Bead: bob-cli-10q — Make Mac Capture’s move-header test decode its checked-in response

[Bead Pages](../README.md) / bob-cli-10q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.6.1.land/README.md) · **Size:** small
**Created:** 2026-12-17 22:15:14 EST

## Description

Predates the Took epic (c0dd1e22, bob-cli-gl.6). The test body only looks up a bundle path and never checks the decoded response. Use the fixture path relative to #filePath like adjacent portable tests, decode the full completion response and assert the project_task_move parent cash.md, parent_route cash, destination cash_goog_exit.md, sigil ^ and open_count 7. Missing or malformed fixtures should fail the test. Verify it executes under SwiftPM and follow linked AGENTS.md.

---

\## Bug

- **Location:** `bob-mac-capture Tests/CaptureCoreTests/ProjectTaskMovePickerPresentationTests.swift:158–163, testResponseDecodesMoveHeader`

Run swift test --filter ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader on the portable target. The test calls Bundle(for: Self.self) but Package.swift declares no fixture resources. Tests/Fixtures/move-complete-mc1.json contains project_task_move. GitHub Actions runs 50207344791 (58798b94) and 50211179855 (220f56c8) both log Test skipped - move-complete-mc1 fixture missing at line 161.

SwiftPM reports a green suite even if the response loses the entire Move picker header.

## References

- file:explicit:a3870cae3a1391f922d0b5b1

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10q: Make Mac Capture’s move-header test decode its checked-in response [open]"]
```
