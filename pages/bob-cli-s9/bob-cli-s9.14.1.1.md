# Bead: bob-cli-s9.14.1.1 — Measure startup and a full background minute

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.1` · **Size:** medium
**Created:** 2026-12-01 16:48:40 EST · **Closed:** 2026-12-01 23:48:30 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:55947a093f169e3f3281f396 | attached via sase artifact create --bead |
| related | file:explicit:74e78d53a5955a2f662289a7 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

background-baseline: extend the isolated Obsidian profiler with a focused background mode and bounded idle duration; record a baseline before runtime changes.

## Notes

[2026-12-01T23:28:07Z · bob-cli-s9.14.1.1--7] PROPOSED FOLLOW-UP: Make the dependency-picker gesture smoke deterministic while offline (or provide a local fixture response); two independent post-hotkey runs fail only at dependency-picker-open because the picker remains on app://obsidian.md/index.html after net::ERR_INTERNET_DISCONNECTED. Evidence: file:monitor-retained-log:pz4tk12544bk and file:monitor-retained-log:5ce3y1y4m5sw.

[2026-12-02T04:44:42Z · bob-cli-s9.14.1.1--b] VERIFIED BACKGROUND BASELINE (fixture date 2026-12-01). Five independent all-enabled background-only samples; exact plugin source e19220198b0eb22c0249e15c070093ab54e7f2d4, clean at run time. Identical build/tool/Bob/Obsidian/config/input provenance and frozen input across samples (input SHA-256 15640fcaab7131e455f20809cedade88bf6c6a055e4140312a03eb9bc5743bd2; 7,728 files; 56,073,429 bytes). Bob 0.6.0; Obsidian 1.15.1; Node v22.14.0. Requested idle: 70,000 ms. The three consecutive one-minute load averages below 5 before runs 1–5 were respectively [4.99, 3.80, 3.12], [3.87, 3.99, 2.83], [3.80, 4.06, 4.16], [3.96, 2.79, 2.57], and [3.79, 2.94, 3.05]. Independent recomputation passed for every aggregate median and nearest-rank p95 (maximum of five); sanitized JSON and Markdown agree.

Raw samples in run order; median; p95:
- coldStartupMs: [5190, 1437, 1537, 1428, 1452]; 1452; 5190.
- startupCpuSelfTimeMs: [5595.761, 5243.493, 5200.274, 5230.229, 5444.535]; 5243.493; 5595.761.
- censusReloadMs: [4415, 4727, 4952, 4514, 4627]; 4627; 4952.
- censusReloadCpuSelfTimeMs: [4302.254, 4611.045, 4818.507, 4403.407, 4474.426]; 4474.426; 4818.507.
- idleWindowRequestedMs: [70000, 70000, 70000, 70000, 70000]; 70000; 70000.
- idleWindowActualMs: [70068, 70076, 70129, 70015, 70073]; 70073; 70129.
- idleCpuSelfTimeMs: [70202.859, 70235.030, 70404.579, 70296.603, 70204.592]; 70235.030; 70404.579.
- idleCpuMsPerActualSecond: [1001.925, 1002.269, 1003.930, 1004.022, 1001.878]; 1002.269; 1004.022.
- longTaskCount: [10, 11, 10, 10, 10]; 10; 11.
- longTaskTotalMs: [1174, 1215, 1328, 1230, 1181]; 1215; 1328.
- longTaskMaxMs: [338, 341, 480, 389, 344]; 344; 480.

Sanitized snapshots: file:explicit:55947a093f169e3f3281f396 (JSON) and file:explicit:74e78d53a5955a2f662289a7 (Markdown). Source JSON/Markdown reports remained private (directory 0700, files 0600); privacy flags confirm no absolute private paths, note names/text, errors, or raw profiles in reports.

[2026-12-02T04:48:30Z · bob-cli-s9.14.1.1--b] Verified five independent all-enabled background-only samples from clean e192201 at the frozen 2026-12-01 fixture; retained sanitized JSON/Markdown snapshots file:explicit:55947a093f169e3f3281f396 and file:explicit:74e78d53a5955a2f662289a7; independently recomputed all 11 medians and nearest-rank p95 values and matched Markdown. Load gate passed before every sample. No epic symbols remain; offline dependency-picker smoke proposal was re-keyed to still-open bob-cli-s9.14.1.

## Dependencies

- **Blocks:** [bob-cli-s9.14.1.2](bob-cli-s9.14.1.2.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.1.md) | [bob-cli-s9.14.1.1](bob-cli-s9.14.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@88bae8e`](https://github.com/bobs-org/bob-plugins/commit/88bae8e1d685411d59f9215eb271a00e6822ab90) | feat(perf): add focused background startup profiling | [bob-cli-s9.14.1.1](bob-cli-s9.14.1.1.md) | 2026-12-01 17:27:15 EST |
| bob-plugins | [`bob-plugins@e192201`](https://github.com/bobs-org/bob-plugins/commit/e19220198b0eb22c0249e15c070093ab54e7f2d4) | test(perf): align dependency hotkey assertion with fix | [bob-cli-s9.14.1.1](bob-cli-s9.14.1.1.md) | 2026-12-01 17:59:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.14.1.1--3][1] | Inspect assigned phase scope before reporting baseline evidence and closing it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.1.md

<!-- sase:referenced-by:end -->
