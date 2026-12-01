# Bead: bob-cli-s9.14.1.1 — Measure startup and a full background minute

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.1` · **Size:** medium
**Created:** 2026-12-01 16:48:40 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

## Description

background-baseline: extend the isolated Obsidian profiler with a focused background mode and bounded idle duration; record a baseline before runtime changes.

## Notes

[2026-12-01T23:28:07Z · bob-cli-s9.14.1.1--7] PROPOSED FOLLOW-UP: Make the dependency-picker gesture smoke deterministic while offline (or provide a local fixture response); two independent post-hotkey runs fail only at dependency-picker-open because the picker remains on app://obsidian.md/index.html after net::ERR_INTERNET_DISCONNECTED. Evidence: file:monitor-retained-log:pz4tk12544bk and file:monitor-retained-log:5ce3y1y4m5sw.

## Dependencies

- **Blocks:** [bob-cli-s9.14.1.2](bob-cli-s9.14.1.2.md) ◐ · ⧖ 2026-12-01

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
