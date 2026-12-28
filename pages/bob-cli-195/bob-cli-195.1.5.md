# Bead: bob-cli-195.1.5 — Obsidian closes finish waiting tasks and can undo it

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.5` · **Size:** medium
**Created:** 2026-12-27 23:04:03 EST · **Closed:** 2026-12-28 06:48:43 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

obsidian: add closeAfter to Bob Ledger Tools and call it from Task Status Cycler after a close has settled, with an in-memory check that skips ordinary closes, one calm notice, undo, and the three copies of the label policy brought up to date.

## Notes

[2026-12-28T11:47:46Z · bob-cli-195.1.5] PROPOSED FOLLOW-UP: Already tracked by bob-cli-18x — npm test fails the task-tags fallback parity assertion at scripts/test-ledger-tools-task-tags.cjs:192. Reproduced the identical #agent description diff in a clean archive of bob-plugins cd4eb98f against the unchanged CLI. The CLI says “Hand to a SASE agent · links it into today” while the fixture still says “Ask Bob to hand this task to a SASE agent”.

[2026-12-28T11:48:43Z · bob-cli-195.1.5] Implemented closeAfter v1, managed gesture batching after Took and walk landing, guarded session undo, and label policy parity in bob-plugins. Build, 102 focused tests, 75 performance tests and docs:check (450 tests) passed. The workspace CLI in a scratch vault verified preview, exact-minute completion, idempotence, cancellation and replacement. npm test had one failure identical on clean cd4eb98f (bob-cli-18x, noted). Synced all three plugins and confirmed 43 unchanged files on the next dry run. No epic symbols remain. Live activation awaits the later phase and a bob with task close-after.

## Dependencies

- **Depends on:** [bob-cli-195.1.2](bob-cli-195.1.2.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.6](bob-cli-195.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.5/README.md) | [bob-cli-195.1.5](bob-cli-195.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@c03be14`](https://github.com/bobs-org/bob-plugins/commit/c03be14684dabde9c398c9fb1fdfabf354e5a53e) | feat(plugins): finish waiting tasks after managed closes and support guarded undo | [bob-cli-195.1.5](bob-cli-195.1.5.md) | 2026-12-28 06:49:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.5][1] | Verify the completed implementation against the phase acceptance criteria | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.5/README.md

<!-- sase:referenced-by:end -->
