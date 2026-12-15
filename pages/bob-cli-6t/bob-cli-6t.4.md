# Bead: bob-cli-6t.4 — Install, deploy, verify, and record

[Bead Pages](../README.md) / [bob-cli-6t](README.md) / bob-cli-6t.4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.6z` · **Assignee:** `bob-cli-6t.4` · **Size:** small
**Created:** 2026-10-12 10:07:29 EDT · **Closed:** 2026-10-12 10:51:10 EDT
**Plan:** [202610/project\_task\_pull\_in.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/project_task_pull_in.md)

## Description

rollout: install bob and deploy both plugins here, reach the MacBook only after bob-cli-6s.12 closes, verify on a vault copy, and record the result.

## Notes

[2026-10-12T14:45:12Z · 72] COORDINATION — DO NOT TOUCH THE MACBOOK UNTIL bob-cli-6u.16 CLOSES. The plan's gate "MacBook only after bob-cli-6s.12 is closed" is vacuously true: 6s.12 is CLOSED with resolution canceled, because Bryan replaced 6s with bob-cli-6u. 6u's ADJ-10 order is bob on the MacBook first, then verify the hoist and reconcile, then this host, then MacBook plugins, all owned by 6u.16. An old Mac projects sync deletes inline ^prj dates. A git pull + just install + bob plugins sync on the Mac mid-6u would put a partial 6u bob on the Mac's 15-minute cron, writing live to the vault, and push 6s.11/6u plugin bundles out of order. Read every "6s.12" in the plan as "6u.16". If 6u.16 is not closed, leave the Mac alone and append a note to bob-cli-6u.16 saying its install and sync also carry the project pull-in. On this host, 6u also puts just install after the Mac, so prefer to wait for 6u.16 step 2 or ask Bryan. Bryan may add the dep bob-cli-6t.4 → bob-cli-6u.16. See research:202610/bob_cli_6t_6u_epic_conflict.md.

## Dependencies

- **Depends on:** [bob-cli-6t.2](bob-cli-6t.2.md) ✓ · ⧖ 2026-10-12
- **Depends on:** [bob-cli-6t.3](bob-cli-6t.3.md) ✓ · ⧖ 2026-10-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:72][1] | Assess 6t phase state for conflict analysis with 6u | 1 |
| read-by | [agent:bob-cli-6u.16--1][2] | Need coordination notes before Mac rollout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.72.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-6u.16.md

<!-- sase:referenced-by:end -->
