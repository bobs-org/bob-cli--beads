# Bead: bob-cli-hd.7 — Navigation hotkeys writers agree the entries they touch

[Bead Pages](../README.md) / [bob-cli-hd](README.md) / bob-cli-hd.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.5q.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.5q.linker.w0.md) · **Assignee:** `bob-cli-hd.7` · **Size:** medium
**Created:** 2026-11-05 10:26:34 EST · **Closed:** 2026-11-05 13:09:23 EST
**Plan:** [202611/pomodoro\_names\_follow\_task\_types.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/pomodoro_names_follow_task_types.md)

## Description

nav-writers: agree every open entry that a deferred link cleanup, Ctrl+Shift+M source, or Task Card MoveTo source touches, in the same write; Ctrl+Shift+M into a new named entry retypes.

## Notes

[2026-11-05T18:09:03Z · bob-cli-hd.7--3] PROPOSED FOLLOW-UP: Investigate block-id prompt wikilink index timing overruns — `npm test` has one failure in unchanged `scripts/test-block-id-prompt-task-wikilink-index-performance.cjs`; isolated run reproduces snapshot/order at 78.7 ms (50 ms budget) and keystroke rank at 15.7 ms (12 ms budget), outside this phase’s navigation writer changes.

[2026-11-05T18:09:23Z · bob-cli-hd.7--3] Verified navigation writer changes: build passes; focused writer tests pass (104); current-checkout docs:check passes after docs-gen; full npm test has one isolated, reproducible timing failure in the unchanged block-id prompt performance test (snapshot/order 78.7 ms vs 50 ms, rank 15.7 ms vs 12 ms), recorded as PROPOSED FOLLOW-UP; bob plugins sync completed; epic-symbols reports none.

## Dependencies

- **Depends on:** [bob-cli-hd.1](bob-cli-hd.1.md) ✓ · ⧖ 2026-11-05
- **Depends on:** [bob-cli-hd.4](bob-cli-hd.4.md) ✓ · ⧖ 2026-11-05
- **Blocks:** [bob-cli-hd.9](bob-cli-hd.9.md) ✓ · ⧖ 2026-11-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-hd.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hd.7.md) | [bob-cli-hd.7](bob-cli-hd.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@8e82734`](https://github.com/bobs-org/bob-plugins/commit/8e82734121e803c42260ee6bcf3c1cdebd1e5b81) | fix(navigation): keep Pomodoro entry names aligned | [bob-cli-hd.7](bob-cli-hd.7.md) | 2026-11-05 13:10:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hd.7--3][1] | Need current phase scope, notes, decisions, and design reference for closeout | 2 |
| read-by | [agent:bob-cli-hd.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hd.7.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hd.land/README.md

<!-- sase:referenced-by:end -->
