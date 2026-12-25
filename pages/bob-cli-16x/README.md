# Bead: bob-cli-16x — Mac clip expansion test sometimes never sees the clipboard-changed status

[Bead Pages](../README.md) / bob-cli-16x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15o.1.land--2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15o.1.land.md) · **Size:** large
**Created:** 2026-12-25 12:30:22 EST

## Description

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureClipExpansionHostedTests.swift::testACopyDuringTheReadKeepsTheStar`
- **Repro:** `swift test --filter CaptureClipExpansionHostedTests.testACopyDuringTheReadKeepsTheStar`

One failure on hosted macOS CI. Pre-landing run 51812883645 (job 160187848407, shard 2, 2026-12-25) failed at line 194 with "Not met before timeout" after 6.2 s, and it was the only failure in that run (7,615 passes). The same test passed in 0.3 to 0.4 s in five other runs: 51798807521, 51813417816 (master a9de7354), 51655993275, 51602107563 and 51575623911. The other 13 tests in the class ran at their usual speed in the failing run. It has not been reproduced on its own, and there is no fail rate beyond 1 in 6.

The change under test was the bob-cli-15o.1 failed-preview fix. From reading the code it cannot reach this test: the test never presses Return and its draft finishes no task. Run 51798807521 had that change except for two added dismissCompletion() calls on the Return path, and this test passed there.

What the test does: it types `*` after `%c`, changes the clipboard counter, releases the fake reply, then waits up to 6 s for a status that starts with "The clipboard changed". Line 195 passed, so the star stayed in the draft, and the clip read ended without that status.

Two paths in the code end the read that way. Neither is confirmed, because the test does not print the status it saw:
1. The hold runs out. CaptureClipExpansion.deadline is 2 s, and inside it fake-bob has to start bash and then python3 for the release gate. The status would then be "Bob took too long to read the clipboard...".
2. The panel loses key focus. windowDidResignKey flushes the hold and cancels the clip read with no status.

First step: put model.statusText in the timeout message, so the next failure names its path. Then remove that dependence from the test and keep its three assertions. Do not lengthen the 2 s deadline in the app for the test's sake.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16x: Mac clip expansion test sometimes never sees the clipboard-changed status [open]"]
```
