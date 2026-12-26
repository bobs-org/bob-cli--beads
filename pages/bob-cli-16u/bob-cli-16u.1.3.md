# Bead: bob-cli-16u.1.3 — Admit an approved launch at once

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.3` · **Size:** medium
**Created:** 2026-12-25 10:16:19 EST · **Closed:** 2026-12-25 11:41:27 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

admit: in sase, give approved-launch admission its own job, woken by a grant, that shares one host-wide lock with TaskTriage.

## Notes

[2026-12-25T16:41:06Z · bob-cli-16u.1.3] PROPOSED FOLLOW-UP: Flaky SASE test under load — tests/ace/tui/test_agents_delta_latency.py::test_mounted_real_timer_routes_index_only_drift_to_delta missed its 3 s freshness limit once in a full scoped run at load average 26 (queries=[], applied=[]). Alone it passed 3 of 3 with this phase and 2 of 2 on clean base 87312d3816. No bead tracks it.

[2026-12-25T16:41:12Z · bob-cli-16u.1.3] PROPOSED FOLLOW-UP: Drop the update-only TaskTriage lock from sase — exclude_older_triage and the older-lock loop in src/sase/scripts/_approved_launch_lock.py only matter while a TaskTriage process from before this phase may still run. Remove them once every host has run a release with this phase.

[2026-12-25T16:41:19Z · bob-cli-16u.1.3] For prove: (1) The launch_admission routine appears on a host after it installs a SASE with this phase and restarts its scheduler. (2) bead.approved_launch.tick_cap still counts per pass, but passes now run on every grant and every minute instead of every five minutes, so it paces less; the daily cap is unchanged. (3) sase-bob docs/dispatch.md still says "per TaskTriage pass"; it is now per admission pass, from either job.

[2026-12-25T16:41:27Z · bob-cli-16u.1.3] Done in sase. The admission pass takes one host-wide lock (approved_launch.lock beside the journal); a caller that finds it taken returns at once and logs who has it. grant() touches approved_launch.doorbell after the commit, and a failed touch never fails the grant. New routine launch_admission (2 s) runs approved_launch_admission on that doorbell with max_quiet 60s. TaskTriage keeps its step every 5 minutes. A TaskTriage from before the update holds its old lock alone, so no pass runs beside it, while the job does run beside the current TaskTriage. A job that finds the lock taken rings again, so a grant made during a pass is not lost. Tests cover two passes at once, a killed pass finished by either job, grant wakes and source report does not, older TaskTriage, and doorbell failure; with the lock removed the three concurrency tests fail. Real routine in a scratch SASE home: job finished 1.9 to 2.6 s after the bell (held grants on an empty project, no real launch measured). sase tool run check: every lint, docs and validation stage passes with the current sase-bob checkout given to symvision; scoped tests 70728 passed, 2 failed. One is bob-cli-jn, which fails the same on the clean base; the other is a timing flake that passes alone (see notes).

## Dependencies

- **Blocks:** [bob-cli-16u.1.14](bob-cli-16u.1.14.md) ◐ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.3/README.md) | [bob-cli-16u.1.3](bob-cli-16u.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.14][2] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.3][3] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-16u.1.8][4] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][5] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
