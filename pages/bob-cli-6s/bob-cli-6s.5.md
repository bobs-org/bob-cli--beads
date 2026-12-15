# Bead: bob-cli-6s.5 — Close and recovery paths respect project blocking

[Bead Pages](../README.md) / [bob-cli-6s](README.md) / bob-cli-6s.5

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.0z.linker.w0` · **Assignee:** `bob-cli-6s.5` · **Size:** small
**Created:** 2026-10-12 08:34:40 EDT · **Closed:** 2026-10-12 09:46:06 EDT
**Plan:** [202610/prj\_task\_dep\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/prj_task_dep_links.md)

## Description

cli-close: successors keep residents of a still-blocked project Blocked and recover residents when their ^prj recovers; recovery parity and PDC tests.

## Notes

[2026-10-12T14:06:45Z · 6z] FYI, no action needed in this phase: a pending plan (project pull-in, docs/task-dependencies.md §12.10, proposed 2026-10-12) will extend plan_successors after this phase lands. Its cli phase waits until bob-cli-6s.5 is closed and on origin/master.
It then reuses your §12.2 step-3 project-blocked verdict for a ^prj candidate ("does this ^prj's project still have reasons after the gesture"). Keeping that check callable for a given project note makes the follow-up smaller.
It also adds additive trigger / hide_removed fields to the unblocked[] / still_blocked[] rows you touch in capture/output.rs.

## Dependencies

- **Blocks:** [bob-cli-6s.12](bob-cli-6s.12.md) ✓ · ⧖ 2026-10-12
- **Blocks:** [bob-cli-6s.13](bob-cli-6s.13.md) ✓ · ⧖ 2026-10-12
- **Depends on:** [bob-cli-6s.2](bob-cli-6s.2.md) ✓ · ⧖ 2026-10-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6y][1] | Check phase status/progress for in-flight epic that the user's change would reverse | 1 |
| read-by | [agent:bob-cli-6t.1][2] | Need overlap-table beads before starting contract phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.6y.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6t.1/README.md

<!-- sase:referenced-by:end -->
