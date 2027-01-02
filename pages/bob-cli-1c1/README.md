# Bead: bob-cli-1c1 — Mac File-under confirm test sometimes times out waiting for the resumed capture to finish

[Bead Pages](../README.md) / bob-cli-1c1

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1bw--2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1bw.md) · **Size:** large
**Created:** 2027-01-01 20:14:25 EST

## Description

`CaptureFileUnderPanelTests.testConfirmSplicesRouteAndResumesSubmit` in `bob-mac-capture`
sometimes times out on macOS CI. It confirms the File-under picker, sees the route added
to the draft, then waits up to 5 s for the capture to finish and the draft to clear.

**What is known.** In the failed run the draft check passed and the picker closed. Then
`waitUntil` at line 172 timed out ("Condition not met before timeout", 5.195 s). The
last-used route was still nil at line 173, so the capture had not succeeded by then.

**Cause: unknown.** Start at `applyRefParentSplicedDraft`, `resumeExplicitSubmit` and
`submitAfterLivePreview` in `CapturePanelModel.swift`. The last one waits at most 2 s for
a live preview. A slow fake-bob process on a loaded runner could run past that wait; this
is a guess, not tested. If the submit is dropped then, a user could hit it too, so check
that before raising the test's timeout.

---

\## Flake report

- **Test:** `BobMacCaptureTests/CaptureFileUnderPanelTests.swift::testConfirmSplicesRouteAndResumesSubmit`
- **Repro:** ``

Failed once and passed once on macOS CI with the same files: failed in run 53214669403
(2027-01-01), passed in run 53220012294 (2027-01-02). It was the only failed test in the
first run. The files were master 1247101a plus the uncommitted snippet Tab fix for
bob-cli-1bw; the test starts no snippet. It was not run alone or repeated on a Mac, so the
fail rate is not known beyond 1 in 2.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c1: Mac File-under confirm test sometimes times out waiting for the resumed capture to finish [open]"]
```
