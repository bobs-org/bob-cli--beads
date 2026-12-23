# Bead: bob-cli-13p.5 — Show the TODO count on every task link

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.5` · **Size:** medium
**Created:** 2026-12-22 16:25:56 EST · **Closed:** 2026-12-22 21:35:58 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

links: add a cross-note count store and paint the count pill on prose task links, Pomodoro ledger rows, relationship chips and Tasks query rows.

## Notes

[2026-12-23T02:35:04Z · bob-cli-13p.5] PROPOSED FOLLOW-UP: Reading view paints a status ring on a daily note Pomodoro Task Link row — the contract (docs/task-link-marks.md rule 5, ledger_rows = skip) says none. Reproduced in real Obsidian on the base build 0561a9c9 and on this one: "## Pomodoros", "- [ ] (0900-0930)", "\t- [[Host#^pick]]" keeps its ring for at least 5 s after opening. Likely cause, not confirmed: the ring processor runs while the list is detached from its heading, so the row is not recognised as a ledger row. Live Preview is correct. scripts/obsidian-task-todos-e2e.cjs asserts the missing ring in Live Preview only; extend it when fixed.

[2026-12-23T02:35:27Z · bob-cli-13p.5] PROPOSED FOLLOW-UP: Checks with a fixed cargo time limit fail while the apollo compile queue is busy — bob-plugins scripts/test-ledger-tools-task-tags.cjs (300 s around a cold `cargo run`) and the bob-cli docs-check tutorial step (`cargo build` limited to 10 minutes) both timed out while queued, and pass (2 s and 108 s) once bob is built. Unrelated to this phase.

[2026-12-23T02:35:38Z · bob-cli-13p.5] PERF NOTE: scripts/test-editor-update-cpu-performance.cjs "synthetic editor updates" missed its cursor or typing budget under host load; tracked by bob-cli-w5. The base build misses it too, balanced runs show no difference (cursor mean 7.6 ms here, 8.2 ms base), and a profile shows none of the new functions running in that workload. api.taskLinks p95 (bob-cli-pg) failed once at load 21 and passed on the rerun.

[2026-12-23T02:35:58Z · bob-cli-13p.5] Added the cross-note count store, api.taskTodos countFor/onChange, and the count pill on prose links, ledger rows, dependency/BLOCKS/MOVED/relation chips and Tasks query rows (bob-ledger-tools 1.196.0, deployed with bob plugins sync, no -F). Verified: unit suite passes (its one failure, the task-tags cargo timeout, passes 17/17 with bob built); new store, link, Reading and performance tests; validate, build:check and docs:check in bob-plugins; just docs-check and just check in bob-cli. Real Obsidian on athena, Live Preview and Reading view, with and without Tasks: links, chips, query rows, tooltip, unsaved edit in another pane, last TODO removed, toggle. test:perf 60/61; the remaining cursor budget is bob-cli-w5 and also fails on base. Follow-ups are in the notes.

## Dependencies

- **Depends on:** [bob-cli-13p.4](bob-cli-13p.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.8](bob-cli-13p.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md) | [bob-cli-13p.5](bob-cli-13p.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a60a625`](https://github.com/bobs-org/bob-cli/commit/a60a625724a5c4e5f8f862e9d8ba2c2ae7d93cdf) | docs(task-links): define the TODO pill that follows a task link | [bob-cli-13p.5](bob-cli-13p.5.md) | 2026-12-22 21:37:52 EST |
| bob-plugins | [`bob-plugins@994abc4`](https://github.com/bobs-org/bob-plugins/commit/994abc4dc1f59220e5393d4c86b1fcf6e4d22937) | feat(ledger-tools): show the TODO count on every link to a task | [bob-cli-13p.5](bob-cli-13p.5.md) | 2026-12-22 21:38:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.5][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-13p.6][3] | Sibling phase notes for context | 1 |
| read-by | [agent:bob-cli-13p.8][4] | Need the count helper notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md

<!-- sase:referenced-by:end -->
