# Bead: bob-cli-t1.15.3 — Measure the Mac acceptance and record it in the runbook and decision record

[Bead Pages](../README.md) / [bob-cli-t1.15](bob-cli-t1.15.md) / bob-cli-t1.15.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Assignee:** `bob-cli-t1.15.3` · **Size:** medium
**Created:** 2026-12-03 03:54:30 EST · **Closed:** 2026-12-03 08:52:09 EST
**Plan:** [202612/capture\_latency\_land\_repairs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:6091c23139c9cd56cba49a34 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

mac-accept: run bench_capture on the Mac against the landed bob-cli master. Ask Bryan to install the exact-SHA app and type the scripted drafts, then run capture-perf-report. Record the Mac p95s in capture-performance.md and correct the latency decision record's evidence.

## Notes

[2026-12-03T13:51:29Z · bob-cli-t1.15.3] Mac numbers for bob-cli-tg (warm tg-covered lanes, Mac post-change bench 2026-12-03, landed master 1b566fd6, artifact file:explicit:6091c23139c9cd56cba49a34): capture-related p50 226.6 / p95 230.3 ms (gate 50 ms, still miss); complete-wikilink-note ([[) p95 526.9 ms; complete-tilde (~) p95 96.7 ms and complete-amp (&) p95 84.7 ms (both now under the 100 ms first-open budget); complete-plus (+) p95 106.2 ms and complete-colon (:) p95 105.4 ms (both still just over 100 ms). Child land agent: please forward these to bob-cli-tg.

[2026-12-03T13:51:41Z · bob-cli-t1.15.3] PROPOSED FOLLOW-UP: Run the owed Mac in-app signpost session — ask Bryan to install the app build from bob-mac-capture master 22e0d5e2, type the scripted drafts (#, =, +, &, ~, a link preview, a commit followed by typing, a hotkey show), then run Scripts/capture-perf-report within the unified-log window and register its JSON on this bead; record panel-order, keystroke-to-paint, local-filter and per-lane process counts in docs/develop/capture-performance.md.

[2026-12-03T13:51:45Z · bob-cli-t1.15.3] PROPOSED FOLLOW-UP: Budget misses outside bob-cli-tg from the 2026-12-03 Mac bench (artifact file:explicit:6091c23139c9cd56cba49a34) — @ route first open p95 147 ms vs 100 ms budget; default (( payload 2.84 MB vs 300 KB without opt-in open-first.

[2026-12-03T13:51:50Z · bob-cli-t1.15.3] PROPOSED FOLLOW-UP: just docs-check stays red on test_every_capture_token_has_a_literal_query_at_its_heading (slash-picker / double-slash-picker literal queries); reproduces identically on the clean base tree with this phase stashed, so it is not from mac-accept.

[2026-12-03T13:52:09Z · bob-cli-t1.15.3] Mac acceptance taken on landed master 1b566fd6: release bob built on the Mac from a scratch copy, bench_capture over SSH (5 runs, 1 warmup, private cache) — artifact file:explicit:6091c23139c9cd56cba49a34 vs baseline file:explicit:3e7c8382ada5351168a964ac. Runbook docs/develop/capture-performance.md now freezes the post-change Mac p95s beside budgets and athena floors with met/missed verdicts (type/name <=50ms met; preview <=150ms all met; first-parse-after-commit 9ms met; (( * ~ & first-open 77-97ms met, @ : \ + 102-147ms miss; capture-related 230ms still misses 50ms gate; default payload 2.84MB still misses). Decision evidence corrected (f895e94e; Mac bench refs; t1.15 repair commits) via authorized memory edit, docs regenerated (decisions.md). Verified: bench self-test 9/9 OK; just check red only on the 3 named non-t1 clippy sites (clip_placement.rs:489, pomodoro_close.rs:368/:385, bob-cli-tf-owned); docs-check single failure reproduces on clean tree (recorded as follow-up). In-app signpost report still owed (no Mac app session) — recorded as PROPOSED FOLLOW-UP, bench-only acceptance per plan.

## Dependencies

- **Depends on:** [bob-cli-t1.15.1](bob-cli-t1.15.1.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-t1.15.2](bob-cli-t1.15.2.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.15.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.3/README.md) | [bob-cli-t1.15.3](bob-cli-t1.15.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8426786`](https://github.com/bobs-org/bob-cli/commit/8426786c27a3d283be50fd4ef3c819f576c1b7d6) | docs(capture): record the Mac post-change acceptance and correct the latency evidence | [bob-cli-t1.15.3](bob-cli-t1.15.3.md) | 2026-12-03 08:53:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.15.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.3/README.md

<!-- sase:referenced-by:end -->
