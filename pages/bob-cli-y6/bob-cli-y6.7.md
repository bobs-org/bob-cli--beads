# Bead: bob-cli-y6.7 — JS instant resolver and placement twin

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.7` · **Size:** medium
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-14 22:48:16 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

js-instant-readers: add the bob-plugins `taskInstants` twin and companion-aware `freshnessTasksSuffixStart`, copy the shared vectors byte for byte, and teach every JS key list about the companions.

## Notes

[2026-12-15T03:47:53Z · bob-cli-y6.7] PROPOSED FOLLOW-UP: Pomodoro-clock task label leaks spaced field values — pomodoroClockTaskLabel (bob-ledger-tools/src/036-pomodoro-clock.js:266, copy in task-status-cycler/src/062-pomodoro-clock.js:277) drops whitespace tokens starting with "[" so only the "[key::" token goes and the value survives ("2026-12-14T19:15]"). Pre-existing for [fresh:: d] / [priority:: high]; once birth writers stamp created_at on every new task the pomodoro_clock_mixed notice will show it routinely. It claims to mirror Rust close_task_text, which keeps fields whole, so the twins already disagree; fix both against the pomodoro_clock vectors.

[2026-12-15T03:48:03Z · bob-cli-y6.7] PROPOSED FOLLOW-UP: Record or retire the JS-only mid-run ^id rule — bob-ledger-tools freshnessTrailingRun({midRunBlock:true}) keeps the f47be84e repair that treats a ^id inside the run as a suffix element (for "^id [unblocked::]"), but Rust trailing_run and docs/freshness.md §3 accept only one trailing ^id. taskInstants uses the contract scan (midRunBlock off) so the resolver matches Rust; freshness writers still differ from Rust on lines like "A ^id [created::D]". Either document the JS repair in §3 with a vector or drop it in favour of bob task tidy.

[2026-12-15T03:48:16Z · bob-cli-y6.7] Verified in bob-plugins: npm test green (12204 unit + 48 perf, 0 fail; build:check and docs inventory pass); tests/fixtures/task_instants vectors.json + README.md copied byte for byte (cross-repo check in scripts/test-ledger-tools-task-instants.cjs) and all 76 TI/TM/TP/TR cases pass through the new bob-ledger-tools taskInstants twin (081-task-instants.js, api.taskInstants v1) plus place idempotence and place/remove round-trip. Freshness placement now shares one trailing-run scan (080a) where closed_at/created_at extend the run (FRESHNESS_TASKS_KEYS unchanged); P21-P26 and UB20 pass; JS removal helpers (markUnblockedLine, tsRemoveNamedField) collapse adjacent duplicates like Rust. Key lists fixed with tests: dependencyCleanTaskText (chips/tooltips), taskReqOwnerName, recordLinkIndexSnippet, nav upsert/insertMissingBulletProperty guard (instant-guarded). bob-cli docs/task-instants.md Rollout updated; just docs-check and the bob-plugins docs-check pass. bob plugins sync deployed bob-ledger-tools and bob-navigation-hotkeys on athena; apollo and the Mac still need bob plugins sync.

## Dependencies

- **Depends on:** [bob-cli-y6.5](bob-cli-y6.5.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y6.8](bob-cli-y6.8.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.7/README.md) | [bob-cli-y6.7](bob-cli-y6.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ff09d64`](https://github.com/bobs-org/bob-cli/commit/ff09d64db79d17f6fa4e4eaf32f9b4229a6b0f37) | docs(tasks): list the bob-plugins task-instant readers in the rollout | [bob-cli-y6.7](bob-cli-y6.7.md) | 2026-12-14 22:49:28 EST |
| bob-plugins | [`bob-plugins@35af585`](https://github.com/bobs-org/bob-plugins/commit/35af58589b819428e0609e6178a5f20f343a255c) | feat(ledger-tools): add the taskInstants twin and companion-aware placement | [bob-cli-y6.7](bob-cli-y6.7.md) | 2026-12-14 22:50:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.7][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.7/README.md

<!-- sase:referenced-by:end -->
