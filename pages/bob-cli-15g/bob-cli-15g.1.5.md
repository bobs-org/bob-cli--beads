# Bead: bob-cli-15g.1.5 — Hand tagged notes to agents from athena

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.5` · **Size:** medium
**Created:** 2026-12-23 21:07:33 EST · **Closed:** 2026-12-24 03:13:39 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

handoff: add bob gkeep sync, which files one armed task per quiet tagged note, exactly once, on the agents.writer host only.

## Notes

[2026-12-24T08:13:30Z · bob-cli-15g.1.5] PROPOSED FOLLOW-UP: `bob agents requests` keeps the 💡 link in `snapshot.title` — a task filed from Keep reports its title as "Rotate the relay key [💡](https://keep.google.com/… \"Open in Google Keep\")". This is how every task with a 💡 link already reads, not new in this phase; decide whether the title an agent gets should leave the link out.

[2026-12-24T08:13:39Z · bob-cli-15g.1.5] Added `bob gkeep sync` (switch `gkeep.sync`, default off; -b -d -f -i -q). It files one armed task per quiet #sase #+name note, only on agents.writer, never for an agent, and never for a shared, pinned, archived, marked or already imported note. The receipt's new `handoff` {block_id, machine, at} is in the prepared record; recovery proves a handoff by block ID plus 💡 link anywhere in the vault. Verified with the stateful fake adapter and synthetic notes only (no live Keep, no vault edits): 26 sync integration tests cover the quiet rule, each gate, a real process exit after all five write steps, aliases and machines, shared notes from fresh and old caches, the 15-minute failure rule, and that `bob agents requests` lists the task as eligible. `sase tool run check` passed (run bb2270e214f273961a1235bdc90fe9e9) and `just docs-check` passed, both on top of abfa8a940. Also listed in the Command Mode catalog as gkeep-sync, like gmail-sync. Not done here, by plan: title marks, launched/refused states, pull's handling of handed-over notes, doctor's sync check, the guide.

## Dependencies

- **Depends on:** [bob-cli-15g.1.1](bob-cli-15g.1.1.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [bob-cli-15g.1.4](bob-cli-15g.1.4.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15g.1.6](bob-cli-15g.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.5/README.md) | [bob-cli-15g.1.5](bob-cli-15g.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d7ea369`](https://github.com/bobs-org/bob-cli/commit/d7ea369702826cdfbc7a7974fdfebf7bb865a1ef) | feat(gkeep): hand tagged Keep notes to agents | [bob-cli-15g.1.5](bob-cli-15g.1.5.md) | 2026-12-24 03:14:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.5][1] | Confirm it closed | 3 |
| read-by | [agent:bob-cli-15g.1.6][2] | See what the handoff phase left for marks | 1 |
| read-by | [agent:bob-cli-15g.1.7][3] | Need earlier phases' notes and follow-ups | 1 |
| read-by | [agent:bob-cli-15g.1.8][4] | Need earlier phase notes for the drill | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.8/README.md

<!-- sase:referenced-by:end -->
