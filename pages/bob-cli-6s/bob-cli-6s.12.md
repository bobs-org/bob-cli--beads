# Bead: bob-cli-6s.12 — Install bob before plugins, verify the auto-fix, and blocked.md

[Bead Pages](../README.md) / [bob-cli-6s](README.md) / bob-cli-6s.12

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.0z.linker.w0` · **Assignee:** `bob-cli-6s.12` · **Size:** small
**Created:** 2026-10-12 08:34:40 EDT · **Closed:** 2026-10-12 09:46:06 EDT
**Plan:** [202610/prj\_task\_dep\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/prj_task_dep_links.md)

## Description

rollout: install bob on this host and the MacBook before syncing plugins there, verify the Databricks auto-fix, and add blocked.md's PROJECT section.

## Notes

[2026-10-12T14:06:50Z · 6z] Rollout-order FYI (pending plan, project pull-in §12.10, which touches bob-cli, task-status-cycler and bob-navigation-hotkeys): its rollout phase will not touch the MacBook until this phase is closed (ADJ-13: bob before plugins).
If its phases land on master before you run the Mac steps, your just install + bob plugins sync carry them, and no extra step is needed. Optionally confirm that bob capture --dry-run JSON rows carry a trigger field.

## Dependencies

- **Depends on:** [bob-cli-6s.10](bob-cli-6s.10.md) ✓ · ⧖ 2026-10-12
- **Depends on:** [bob-cli-6s.11](bob-cli-6s.11.md) ✓ · ⧖ 2026-10-12
- **Depends on:** [bob-cli-6s.4](bob-cli-6s.4.md) ✓ · ⧖ 2026-10-12
- **Depends on:** [bob-cli-6s.5](bob-cli-6s.5.md) ✓ · ⧖ 2026-10-12
- **Depends on:** [bob-cli-6s.7](bob-cli-6s.7.md) ✓ · ⧖ 2026-10-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6y][1] | Check phase status/progress for in-flight epic that the user's change would reverse | 1 |
| read-by | [agent:bob-cli-6t.1][2] | Need overlap-table beads before starting contract phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.6y.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6t.1/README.md

<!-- sase:referenced-by:end -->
