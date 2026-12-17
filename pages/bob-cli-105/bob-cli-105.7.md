# Bead: bob-cli-105.7 — ledger-tools api.taskRecur v1, a byte-for-byte JS twin on the shared vectors

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.7` · **Size:** medium
**Created:** 2026-12-16 10:42:06 EST · **Closed:** 2026-12-16 18:26:22 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

js_twin: twin the rule engine, shorthand, labels, ID mint, and spawn/lifecycle planners in bob-ledger-tools. Expose them as api.taskRecur v1 with archive-ID and config readers, add vectors and copy-check tests, add the inverse pair to both JS inverse tables, and keep the reserved label out of suggestion rows.

## Notes

[2026-12-16T23:26:22Z · bob-cli-105.7] Ported api.taskRecur v1 and the JavaScript recurrence twin, copied shared vectors, added inverse/suggestion handling, docs, and authorized memory records; verified build, 37 focused tests, docs:check, and plugin sync. epic-symbols reported none.

## Dependencies

- **Blocks:** [bob-cli-105.11](bob-cli-105.11.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-105.4](bob-cli-105.4.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-105.8](bob-cli-105.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.7/README.md) | [bob-cli-105.7](bob-cli-105.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7b59f48`](https://github.com/bobs-org/bob-cli/commit/7b59f485fab93a7ad96a8559759958efb694ac22) | docs(memory): record Bob-owned recurring task semantics | [bob-cli-105.7](bob-cli-105.7.md) | 2026-12-16 18:29:24 EST |
| bob-plugins | [`bob-plugins@104d39d`](https://github.com/bobs-org/bob-plugins/commit/104d39dd3f5bdafe11433f2e8c9acea8a323c556) | feat(ledger-tools): add taskRecur v1 recurrence planner | [bob-cli-105.7](bob-cli-105.7.md) | 2026-12-16 18:30:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.7][1] | Confirm phase scope, authorized memory decisions, and design references before finalizing implementation | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.7/README.md

<!-- sase:referenced-by:end -->
