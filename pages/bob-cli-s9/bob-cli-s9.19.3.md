# Bead: bob-cli-s9.19.3 — Time-slice the burst refresh coordinator's flush

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.3` · **Size:** medium
**Created:** 2026-12-04 04:01:46 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:1dfd12d27b10852c22f8000f | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

burst-slicing: in bob-plugins, make the bob-ledger-tools burst coordinator run queued refresh lanes one per macrotask instead of in one synchronous flush, with fake-timer tests, a deploy, and a matched real-Obsidian background profile showing idle Long Tasks back near the pre-coordinator level.

## Notes

[2026-12-04T09:29:32Z · bob-cli-s9.19.3--1] PROPOSED FOLLOW-UP: Make fresh-checkout test setup explicit — `npm test` failed the dependency preflight in this checkout and reproduced the same way on clean base 75441d40, which also instructs `npm ci`; dependencies are now installed in the working checkout so phase verification can continue.

[2026-12-04T16:55:16Z · bob-cli-s9.19.3--4] Verification result from monitor 984vsmttxehf (Dec 4, athena): npm test passed (11221 tests), performance suite passed (47), validate passed (12/12), and bob plugins sync completed (0 copied, all current). Matched background profiles used fixture date 2026-12-03 and input SHA 35b935cf3943aa7fe38b193a0299a57a11b9f63ed3fc4aa3fb93e21917fe925e; plugin source 75441d40 baseline vs 512e65b9 final. Long Task count median was 24 -> 24, failing the 7-11 target. LongTaskMaxMs median was 387 -> 364 ms (pass); idleCpu:bob-ledger-tools was 17115.269 -> 17135.271 ms (final under 18833.65). The earlier 9-count control reports used input SHA 2584cc534068830d09c57696a71b5341a667cb5a5ba89f183b5deef6eada61d0, so the current result does not match that historical fixture; no incremental Long Task count change appears between these measured builds. Gesture results: walk 155.80 ms / 1 Long Task vs s9.18 1755.85 ms / 42; close_task 2446.60 ms / 7 vs 2148.05 ms / 25. Walk does not exceed 30. Background Long Task target remains unresolved; sanitized artifacts were not registered and this phase remains in progress.

[2026-12-04T17:30:40Z · bob-cli-s9.19.3] Attribution (file:explicit:1dfd12d27b10852c22f8000f; scratch lane trace + CPU stacks, 7 single background samples on the 35b935 fixture, unlocked host load 5-20): slicing works, but each coordinator idle Long Task is ONE lane, freshness-status-bar/freshness-marks (~135 ms, once per 2 s max-deferral flush while Obsidian cold-indexes the vault copy), so slicing cannot split it. Root cause: freshnessSnapshotDateField (src/225-plugin-freshness-note-cache.js) treats Tasks 8.6 TasksDate wrappers with a null moment (task.due/task.start of undated tasks) as unrepresentable, so every freshnessBuildMemo clears the per-note cache and re-evaluates all ~5,100 tasks (110-125 ms). Coordinator samples: 23-27 Long Tasks = 7 startup + 8-10 freshness lanes + 8-11 indexing work it does not schedule (Dataview, block-id-prompt basename index, navGroupsTreeHandleChanged, relationIndexApplyFile, a bank spawn). Coordinator-off control on the same fixture: 9 and 32, so the historical 9 (fixture 2584cc) is not a matched baseline. The remainder goes to a child epic.

## Dependencies

- **Blocks:** [bob-cli-s9.19.4](bob-cli-s9.19.4.md) ◐ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@902161c`](https://github.com/bobs-org/bob-plugins/commit/902161c0e8a35004b8857fdcaa2a3271c74d3265) | perf(ledger-tools): slice burst refresh lanes across tasks | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 2026-12-04 04:23:07 EST |
| bob-plugins | [`bob-plugins@cdefbc4`](https://github.com/bobs-org/bob-plugins/commit/cdefbc4d4ed14398a45c56a2af92bd2bbb50c8df) | fix(bob-ledger-tools): coalesce burst lanes between slices | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 2026-12-04 06:01:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.3--2][1] | Need current acceptance notes and status before evaluating verification results | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md

<!-- sase:referenced-by:end -->
