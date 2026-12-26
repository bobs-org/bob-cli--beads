# Bead: bob-cli-17p.1.2 — Recheck the vault reports quietly

[Bead Pages](../README.md) / [bob-cli-17p.1](bob-cli-17p.1.md) / bob-cli-17p.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-17p.plan.md) · **Assignee:** `bob-cli-17p.1.2` · **Size:** medium
**Created:** 2026-12-26 08:05:00 EST · **Closed:** 2026-12-26 09:40:48 EST
**Plan:** [202612/review\_walk\_landing\_speed\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md)

## Description

quiet-reports: areas, projects, notebooks, and albums keep their last good report on screen, refetch only when needed, and notify only when something shown changed.

## Notes

[2026-12-26T14:39:30Z · bob-cli-17p.1.2] HANDOFF for quiet-bank and landing-proof: the shared recheck rules live in bob-ledger-tools src/240x-plugin-report-recheck.js. reportRecheckService(prefix, Api) names one service; bank can add its own beside PROJECTS_/AREAS_/NOTEBOOK_/ALBUM_RECHECK. Constants: REPORT_MAX_AGE_MS 5 min, REPORT_WRITE_QUIET_MS 1 s, REPORT_WRITE_MAX_WAIT_MS 5 s, REPORT_PROMPT_DELAY_MS 300 ms. Causes passed to the scheduler: write, switch, focus, prompt. States now carry outdated (show the stale cue) and checking; stale/refreshing keep their old meaning for write guards. Subscribers hear only visible changes unless they pass {transitions: true}. Vault events call api<Api>Invalidate(reason, {passive: true}); automatic syncs are quiet. An unchanged answer keeps the same report object and repaints nothing. Reads and news go through burstRefreshRunLane, so api.landingHold holds them (tested on all four services). The rules table is in docs/develop/architecture.md, Shared vault reports. Not run in real Obsidian: this host has none, so landing-proof should watch for it there.

[2026-12-26T14:39:40Z · bob-cli-17p.1.2] PROPOSED FOLLOW-UP: Chapters cabinet shows "stale" during a normal reference-library recheck — 241ti/241tk read the ref-library detail state, which is outside the four report services this phase changed, so it still shows the cue on every recheck.

[2026-12-26T14:39:49Z · bob-cli-17p.1.2] PROPOSED FOLLOW-UP: flaky test-task-status-cycler-today-links "a pane that opens before the vault write takes the edit itself" — already tracked by bob-cli-12q. New evidence: failed 1 of 24 on a clean base (8eced1f2) under load; passed in both full runs on the final tree.

[2026-12-26T14:39:59Z · bob-cli-17p.1.2] PROPOSED FOLLOW-UP: editor and task-link timing budgets fail on a busy apollo — CPU budget already tracked by bob-cli-w5. At load 11-22 a clean base (1dcfbded) also missed session open (52-54 ms, budget 50), typed keystroke p95 (21.8 ms, budget 12), tree index build (32 ms, budget 30), typing/cursor CPU, and the expanded editor workload (2 of 2 runs; this change 1 of 2, identical work counters).

[2026-12-26T14:40:12Z · bob-cli-17p.1.2] PROPOSED FOLLOW-UP: bob-plugins npm run build and build:check take about 2 minutes on a busy host — scripts/build-plugins.mjs starts one node --check per source fragment (about 1,600), one after another, and cannot build a single plugin. Checking in parallel or adding a plugin filter would cut most of that.

[2026-12-26T14:40:48Z · bob-cli-17p.1.2] The projects, areas, notebooks and albums reports now recheck quietly under one set of rules: a note switch refetches only a report older than 5 minutes, writes are grouped (1 s quiet, 5 s at most), an unchanged answer repaints nothing, and cards show the stale cue only when a report is really outdated (bob-ledger-tools 1.219.0, on top of 1dcfbded). Verified on apollo: 14,861 unit tests passed, 0 failed, 9 skipped, including 95 new ones for the rules on all four services and the landing hold; validate and docs:check pass. Timing tests: 61 of 66 passed at machine load about 19; in alternating reruns a clean base missed the same limits, so these are load, not this change (bob-cli-w5 and note 4). The today-links flake bob-cli-12q failed 2 of 5 early reruns of this change under heavy load, then 0 of 24 against 1 of 24 on the clean base, and passed in the last two full runs. Deployed to the apollo vault with bob plugins sync, no force, bundles byte-identical. Not run in real Obsidian; landing-proof does that.

## Dependencies

- **Blocks:** [bob-cli-17p.1.3](bob-cli-17p.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-17p.1.5](bob-cli-17p.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-17p.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.2/README.md) | [bob-cli-17p.1.2](bob-cli-17p.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7b5b7d4`](https://github.com/bobs-org/bob-plugins/commit/7b5b7d4020ce61c8301f9549568d3cdc50c98466) | perf(ledger-tools): recheck the vault reports quietly | [bob-cli-17p.1.2](bob-cli-17p.1.2.md) | 2026-12-26 09:41:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17p.1.2][1] | Need the phase scope and design file | 4 |
| read-by | [agent:bob-cli-17p.1.3][2] | See how the quiet recheck of vault reports landed | 1 |
| read-by | [agent:bob-cli-17p.1.4][3] | Check status and handoffs for cheap-repaints | 1 |
| read-by | [agent:bob-cli-17p.1.5][4] | See what lane-quiet phase said about bypassing lanes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.5/README.md

<!-- sase:referenced-by:end -->
