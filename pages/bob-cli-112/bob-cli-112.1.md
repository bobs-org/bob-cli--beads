# Bead: bob-cli-112.1 — bob-ledger-tools Today Walk queue engine and api.todayWalk v1

[Bead Pages](../README.md) / [bob-cli-112](README.md) / bob-cli-112.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9u.plan.md) · **Assignee:** `bob-cli-112.1` · **Size:** medium
**Created:** 2026-12-19 06:49:47 EST · **Closed:** 2026-12-19 07:17:25 EST
**Plan:** [202612/today\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk.md)

## Description

today-walk-queue-api: enrich todayCache metadata, build pure todayWalkQueueFromTasks, expose memoized api.todayWalk v1, and add TW1-TW6 oracle parity tests.

## Notes

[2026-12-19T12:17:05Z · bob-cli-112.1] PROPOSED FOLLOW-UP: test-ledger-tools-task-tags.cjs cargo timeout — spawnSync cargo ETIMEDOUT on the five-reserved fallback fixture (300s); reproduces on a cold bob-cli compile, already tracked by bob-cli-10f

[2026-12-19T12:17:25Z · bob-cli-112.1] Phase 1 landed in bob-plugins: todayCache meta (endLine, todayBuildCacheMeta/todayCacheFields, budgetSummary, offClockKeys), todayWalkQueueFromTasks, memoized api.todayWalk v1, TW1-TW6 plus extras. npm run build; 22 today-walk + existing today tests pass; fragment 290=982/1000; validate and bundle ceilings pass. npm test: 13015 pass, 1 fail is spawnSync cargo ETIMEDOUT in test-ledger-tools-task-tags.cjs (bob-cli-10f), unrelated to this phase.

## Dependencies

- **Blocks:** [bob-cli-112.2](bob-cli-112.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-112.3](bob-cli-112.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-112.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.1/README.md) | [bob-cli-112.1](bob-cli-112.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ed9e496`](https://github.com/bobs-org/bob-plugins/commit/ed9e496b0bcf62f34e257d39f2e56d1d18fb9534) | feat(ledger-tools): add api.todayWalk v1 queue engine | [bob-cli-112.1](bob-cli-112.1.md) | 2026-12-19 07:19:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-112.1][1] | Need the phase scope, design file, notes, and DECISIONS before planning | 4 |
| read-by | [agent:bob-cli-112.4][2] | Check notes from Phase 1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.4/README.md

<!-- sase:referenced-by:end -->
