# Bead: bob-cli-xv — Mac CaptureWikilinkTaskPanelTests.testIDPromptEscapeReturnsToTheCompletedRows times out returning to open tasks

[Bead Pages](../README.md) / bob-cli-xv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-xr.land` · **Size:** large
**Created:** 2026-12-14 01:22:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jk][1] | Sibling hosted capture-panel picker test that times out on some macOS CI runs. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jk/README.md

<!-- sase:links:end -->

## Description

`CaptureWikilinkTaskPanelTests.testIDPromptEscapeReturnsToTheCompletedRows` (bob-mac-capture) timed out once in its last wait and passed on an unchanged tree.

Proposed by bob-cli-xr.5 (note #5) and triaged by the bob-cli-xr land agent. The failing snapshot changed only Settings version rows and the version store; the test came from ca8f86cf (Link to Task completed scope), before that epic.

The wait that expired is line 740, `waitForScope(model, closed: false)`: after Escape from the ID prompt the test toggles the picker back to open tasks with the filter "oven" still set, then waits for `includesClosedTasks == false` and the open row count. Every earlier assertion in the test had passed, so the toggle back, or its reply, was lost or never published. Root cause is not known. Check whether `togglePickerClosedTasks()` can be dropped while the reopened picker is still settling, which would be an app bug and not only a test race.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureWikilinkTaskPanelTests.swift::testIDPromptEscapeReturnsToTheCompletedRows`
- **Repro:** `Scripts/macos-ci-check (bob-mac-capture)`

Failed 1 of 8 observed macOS CI runs: run 49211402870 (snapshot b8526cdf, 2026-12-14), `CaptureWikilinkTaskPanelTests.swift:740: failed - Condition not met before timeout` after 5.426 s; it was the only failure in 6,424 tests. It passed in 0.33-0.62 s in runs 49018336938, 49165620821, 49177452215, 49182137283, 49204295051, 49214821935 (the rerun of the same change) and 49219209413. CI runs the suite serially.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xv: Mac CaptureWikilinkTaskPanelTests.testIDPromptEscapeReturnsToTheCompletedRows times out returning to open tasks [ready]"]
```
