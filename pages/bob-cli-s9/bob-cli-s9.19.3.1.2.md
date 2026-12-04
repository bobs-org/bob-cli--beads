# Bead: bob-cli-s9.19.3.1.2 — Attribute idle Long Tasks to burst lanes in the Obsidian profiler

[Bead Pages](../README.md) / [bob-cli-s9.19.3.1](bob-cli-s9.19.3.1.md) / bob-cli-s9.19.3.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) · **Assignee:** `bob-cli-s9.19.3.1.2` · **Size:** medium
**Created:** 2026-12-04 12:33:16 EST · **Closed:** 2026-12-04 13:08:15 EST
**Plan:** [202612/burst\_long\_task\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:0bf1638ccf5974a26cc2a213 | attached via sase artifact create --bead |
| related | file:explicit:4f5e003ab50210fb6dfb9e46 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

lane-trace: in bob-plugins, add an opt-in --lane-trace to obsidian-perf.cjs and run-obsidian-perf-repeat.cjs that times every burst-coordinator lane run from outside the plugin, and reports idle Long Tasks, Long Tasks that overlap a lane run, and per-lane totals in the sanitized reports, with tests.

## Notes

[2026-12-04T18:08:00Z · bob-cli-s9.19.3.1.2] lane-trace result (bob-plugins scripts only, no plugin source; uncommitted at note time, committed by this turn). -l/--lane-trace on obsidian-perf.cjs (with and without --background-only) and run-obsidian-perf-repeat.cjs (forwarded to every sample). configuration.laneTrace joins IDENTITY_FIELDS, SHARED_COMPARISON_FIELDS and MATCHED_GESTURE_FIELDS, so traced and untraced runs refuse to aggregate or compare. After the census pass and before the idle mark, the runner wraps plugins["bob-ledger-tools"].burstRefreshCoordinator.run; every work fn becomes a timing wrapper (sliced, direct, bypass), buffered in the renderer (cap 50,000, overflow counted as droppedRuns). A missing plugin or coordinator gives laneTrace {status:"unavailable", reason} and still counts idle Long Tasks. Attribution (obsidian-perf-support.cjs): an idle-window Long Task (existing window classification) is lane-attributed when a traced run of at least 50 ms overlaps it (open intervals); the largest overlap owns it. scenario.laneTrace.idle = longTasks {count,totalMs,maxMs}, laneAttributed {+byLane}, unattributed {+shortLaneOverlapCount}, laneRunCount, lanes {runs,totalMs,maxMs,over50Ms (strictly >50)}. Lane keys outside /^[a-z0-9][a-z0-9._:-]{0,79}$/i report as unrecognized-lane. Repeat: idleLongTaskCount and laneLongTaskCount are appended after the existing metrics (unchanged order) in samples, the aggregate and the matched comparison, with median and p95. laneLongTaskCount is null/n/a when the trace is unavailable (a coordinator-off control); mixed availability fails. The aggregate and comparison carry per-lane medians and p95s. Docs: docs/develop/validation.md. Tests: new scripts/test-obsidian-perf-lane-trace.cjs (vm renderer driving the real coordinator from the bob-ledger-tools bundle: direct, bypass and sliced runs recorded; run() results unchanged; idempotent install; dropped runs; unavailable reasons; replaced coordinator; end-to-end attribution), plus 5 new tests in test-obsidian-perf.cjs and 6 in test-obsidian-perf-repeat.cjs. npm test exit 0 (11,276 unit pass / 0 fail; 47/47 perf). npm run docs:check passed. bob plugins sync: 0 copied, 34 unchanged. REAL SAMPLE (athena, xvfb-run, obsidian-perf.cjs --background-only --lane-trace -i 70000 --fixture-date 2026-12-03, /snap Obsidian 1.15.1, bob 0.6.0; plugin-root bob-plugins 7df35a63, byte-identical to the deployed vault, bob-ledger-tools main.js 3083da8e; input fingerprint c2f56c85; host load about 8 on 64 cores). Long Tasks overall 27 (startup 6, unassigned 1, idle 20). IDLE: 20 Long Tasks, 1994 ms total, 192 ms max. LANE-ATTRIBUTED: 11, 1372 ms (freshness-status-bar 10, freshness-marks 1). UNATTRIBUTED: 9, 622 ms, max 114 ms (0 overlap only sub-50 ms runs). 572 runs traced (570 idle), 0 dropped, coordinator not replaced. PER-LANE idle (runs / total ms / max ms / over 50 ms): freshness-status-bar 13 / 1342.4 / 192.0 / 10; freshness-marks 13 / 198.2 / 101.4 / 2; relation-index-publish 37 / 114.2 / 12.1 / 0; the other 19 lanes are at most 1.8 ms total and 0.2 ms max each. idleCpu bob-ledger-tools 17632 ms. Sanitized reports: file:explicit:0bf1638ccf5974a26cc2a213 (JSON), file:explicit:4f5e003ab50210fb6dfb9e46 (Markdown).

[2026-12-04T18:08:05Z · bob-cli-s9.19.3.1.2] PROPOSED FOLLOW-UP: freshness-status-bar still owns most idle lane Long Tasks with the freshness-snapshot fix (7df35a63) deployed. In this phase's real lane-traced sample it ran 13 times at about 103 ms average (max 192 ms, 10 runs over 50 ms) and owned 10 of the 20 idle Long Tasks (freshness-marks owned 1). burst-acceptance's "median 0 lane-attributed Long Tasks" target is therefore likely to fail on this build. This corroborates bob-cli-s9.19.3.1.1 note #2 (the O(all tasks) signature pass is about 52 of 75 ms per rebuild). Cold indexing also dirties many notes per 2 s flush. This sample did not isolate which cost dominates; a CPU profile of the lane would. Cut or yield that work before burst-acceptance spends its multi-hour matched run.

[2026-12-04T18:08:15Z · bob-cli-s9.19.3.1.2] Verified: --lane-trace on obsidian-perf.cjs and run-obsidian-perf-repeat.cjs (forwarded, part of the shared identity; traced and untraced runs refuse to compare), with idle, lane-attributed and per-lane reporting plus idleLongTaskCount/laneLongTaskCount in samples, aggregates and the matched comparison. npm test exit 0 (11,276 unit / 47 perf) and docs:check passed. A real traced background sample on the deployed build (7df35a63) gave 20 idle Long Tasks, 11 lane-attributed (freshness-status-bar 10, freshness-marks 1), 572 runs traced, 0 dropped. Reports: file:explicit:0bf1638ccf5974a26cc2a213 / file:explicit:4f5e003ab50210fb6dfb9e46.

## Dependencies

- **Blocks:** [bob-cli-s9.19.3.1.3](bob-cli-s9.19.3.1.3.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md) | [bob-cli-s9.19.3.1.2](bob-cli-s9.19.3.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@90187e5`](https://github.com/bobs-org/bob-plugins/commit/90187e52536304e599104ebc5a75b7d0491f80a1) | feat(perf): attribute idle Long Tasks to burst lanes with --lane-trace | [bob-cli-s9.19.3.1.2](bob-cli-s9.19.3.1.2.md) | 2026-12-04 13:08:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.3.1.2][1] | Check which lane-trace report artifacts are already registered on this bead | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md

<!-- sase:referenced-by:end -->
