# Bead: bob-cli-14p — capture-perf-report reports seconds for async spans that took milliseconds

[Bead Pages](../README.md) / bob-cli-14p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 10:04:11 EST

## Description

\## Bug

- **Location:** `bob-mac-capture Scripts/capture-perf-report, analyze()`

Save these two complete 20 ms intervals, where Swift resumed the async call on another thread, as sp.log:

    2026-12-23 09:00:00.000000-0500 0x111 Signpost 0x0 77 0 [spid 0x1, process, begin] BobMacCapture: [org.bobs.bob-mac-capture:capture] clip-expand
    2026-12-23 09:00:00.020000-0500 0x222 Signpost 0x0 77 0 [spid 0x1, process, end] BobMacCapture: [org.bobs.bob-mac-capture:capture] clip-expand
    2026-12-23 09:00:03.000000-0500 0x222 Signpost 0x0 77 0 [spid 0x2, process, begin] BobMacCapture: [org.bobs.bob-mac-capture:capture] clip-expand
    2026-12-23 09:00:03.020000-0500 0x111 Signpost 0x0 77 0 [spid 0x2, process, end] BobMacCapture: [org.bobs.bob-mac-capture:capture] clip-expand

Run `Scripts/capture-perf-report --input sp.log --format table`. It prints one clip-expand span of 3020 ms. It should print two of 20 ms.

Root cause: `analyze()` pairs by (pid, thread, name), and `CaptureSignpost.measure` spans an await. Fix: pair by the `spid` the log line already carries, falling back to (pid, name). `completion-context` looks up `last_end` by thread too, so check that join. Extend Scripts/test_capture_perf_report.py.


In a 200-sample Mac run clip-expand took p50 22 ms and the script printed 3535 ms. The parse, completion and preview spans in the same log were also off by seconds.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14p: capture-perf-report reports seconds for async spans that took milliseconds [open]"]
```
