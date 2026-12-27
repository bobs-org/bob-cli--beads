# Bead: bob-cli-183.1.2 — Link at pickup from bob tick

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.2` · **Size:** small
**Created:** 2026-12-26 16:16:12 EST · **Closed:** 2026-12-27 00:01:19 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

tick_step: run `bob agents today -w` as a five-minute `agents` step in `bob tick`, right after `snooze`, with its receipt summary, off switch and docs.

## Notes

[2026-12-27T05:01:19Z · bob-cli-183.1.2] Added the `agents` step to `bob tick`, right after `snooze`: `bob agents today -w -q -f json`, every 5m, 2m ceiling, same today-note gate. Summary reads `linked 2 under FIX, RSCH` or `nothing to link`; warnings go to the row detail. A deferred run waits without using its interval. A host in notes.servers (server_host) and a tick run by an agent (agent_refused) are reported as skipped, not failed, so a tick stays green. `tick.steps.agents: off` turns it off; the shared config is untouched, and docs/tick.md warns that naming the step stops ticks on hosts with an older Bob. Tests cover order, cadence, off, wrong writer, a missing daily note that keeps its interval, and a real claim by another host that the next tick links, with a removed link staying removed. Verified on base 72f6cad1f: `sase tool run check` passed (run 13799348ab3533a4cc4e3f2b6ef9ec06) and `just docs-check` passed. On the real config only the read-only `bob tick -d` was run. Not deployed: the Mac needs the new Bob before the step runs there.

## Dependencies

- **Depends on:** [bob-cli-183.1.1](bob-cli-183.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.7](bob-cli-183.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.2/README.md) | [bob-cli-183.1.2](bob-cli-183.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2e8afc6`](https://github.com/bobs-org/bob-cli/commit/2e8afc695cb47a10ec5856e182a741b71fe71ee3) | feat(tick): link the tasks agents picked up every five minutes | [bob-cli-183.1.2](bob-cli-183.1.2.md) | 2026-12-27 00:02:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-183.1.4][2] | Sibling phase notes for capture_home | 1 |
| read-by | [agent:bob-cli-183.1.6][3] | Sibling phase notes for the task_card phase | 1 |
| read-by | [agent:bob-cli-183.1.7][4] | Sibling phase notes for the finish phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->
