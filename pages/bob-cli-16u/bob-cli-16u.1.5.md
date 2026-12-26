# Bead: bob-cli-16u.1.5 — Let a claim land on an edited task

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.5` · **Size:** medium
**Created:** 2026-12-25 10:16:20 EST · **Closed:** 2026-12-25 11:44:10 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

claim: in bob-cli, add claim_task v2, which no longer compares the full task text, and queue v1 while the enrolled Mac only knows v1.

## Notes

[2026-12-25T16:43:58Z · bob-cli-16u.1.5] PROPOSED FOLLOW-UP: a held claim_task v2 can preview old words — src/native/conflicts/report.rs held() falls back to the text recorded when the claim was queued whenever the change cannot be made now. If a v2 claim is held for another reason (another agent linked, task closed) on a task that was also edited, the Conflict Card diff shows the edit being undone, although making the claim would keep it. Found by reading the code, not reproduced. Display only: retry is offered only once the change can be made, and then the real result is shown.

[2026-12-25T16:44:10Z · bob-cli-16u.1.5] claim_task v2 landed: claimed() skips only check_intent; an operation carries its own version; claims list [1, 2]; a server queues the newest version the enrolled Mac can make (v1 for an old Mac) and never writes directly instead. Event IDs ignore the version, so a retry after the Mac updates queues nothing new. Also fixed delivery's check for claims a merge took out: it now looks for the agent link and pickup row, because the old text comparison would miss a v2 claim on edited words. Verified: sase tool run check green (49 binaries, 6891 passed, 0 failed), just docs-check green, and a drill on scratch vaults with the installed v1-only bob as the Mac: it got v1 and still asked about an edit; it left a v2 claim pending and reported it; after the update the v2 claim landed on the edited task with no conflict. The decision record queued-claims-land-on-edited-tasks is left to the prove phase, as the plan says.

## Dependencies

- **Blocks:** [bob-cli-16u.1.11](bob-cli-16u.1.11.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.5/README.md) | [bob-cli-16u.1.5](bob-cli-16u.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6dead4f`](https://github.com/bobs-org/bob-cli/commit/6dead4faf1a20b594c57f31717924e3266a31a79) | feat(agents): let a queued claim land on an edited task | [bob-cli-16u.1.5](bob-cli-16u.1.5.md) | 2026-12-25 11:45:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.14][2] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.5][3] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-16u.1.8][4] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][5] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
