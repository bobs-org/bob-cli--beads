# Bead: bob-cli-105.9 — Link-based, transcluded, Pomodoro, and counted closes never end a series

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.9` · **Size:** medium
**Created:** 2026-12-16 10:42:06 EST · **Closed:** 2026-12-16 21:05:22 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

linked_closes: route every rewriteTaskLineForLocalFallback caller and the counted-range and command-missing fallbacks through commitClose for recurring targets, refuse recurring lines in the local writers, refuse cycling a recurring row to `-`, and unlock or correct the successor offer-close.

## Notes

[2026-12-17T02:05:22Z · bob-cli-105.9] Routed counted and transcluded recurring closes through taskRecur, guarded local Done/Cancelled writers, fixed open-mark parsing and counted line mapping, and corrected successor offer-close copy. Verified plugin build and build:check, 50 focused tests, clean diff checks, targeted plugin syncs, and no epic symbols.

## Dependencies

- **Blocks:** [bob-cli-105.13](bob-cli-105.13.md) ◐ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-105.8](bob-cli-105.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.9/README.md) | [bob-cli-105.9](bob-cli-105.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@390e02f`](https://github.com/bobs-org/bob-plugins/commit/390e02f4e7d15e9654f3e785b7ca942e42440ff4) | feat(recurrence): route linked closes through taskRecur | [bob-cli-105.9](bob-cli-105.9.md) | 2026-12-16 21:07:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.10][1] | Need sibling phase status before implementing honest_cancel | 1 |
| read-by | [agent:bob-cli-105.9][2] | Need the phase scope, notes, design file, and governing epic decisions before completing assigned work | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.9/README.md

<!-- sase:referenced-by:end -->
