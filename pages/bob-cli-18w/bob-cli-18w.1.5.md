# Bead: bob-cli-18w.1.5 — Name a requirement from the Copy card and Ctrl+6

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.5` · **Size:** small
**Created:** 2026-12-27 13:49:17 EST · **Closed:** 2026-12-27 16:34:22 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

name-rows: offer the Copy card's B row on an unnamed requirement as it is for a note, and make Ctrl+6 refuse a name that differs only in case.

## Notes

[2026-12-27T21:32:28Z · bob-cli-18w.1.5] PROPOSED FOLLOW-UP: Already tracked by bob-cli-18x — npm test failed only at scripts/test-ledger-tools-task-tags.cjs:180. With both trees clean (bob-plugins a5cd5c4f, bob-cli 5211017bd), the same test reproduced the identical #agent description mismatch. The CLI returns “Hand to a SASE agent · links it into today” while the fixture expects “Ask Bob to hand this task to a SASE agent”.

[2026-12-27T21:34:22Z · bob-cli-18w.1.5] Verified B names and copies an open or dropped requirement on its own line, leaves drawer checklists alone, and ignores the birth minute in suggestions. Ctrl+6 rejects case-insensitive collisions on add and direct or linked rename while allowing a row to change its own case. All 198 focused tests, 75 performance tests, docs:check and real Obsidian rename/undo scenarios passed. Synced block-id-prompt 1.50.1 and bob-navigation-hotkeys 2.147.0, with Obsidian smoke passing before and after sync including deployed files. The only npm test failure reproduced unchanged on the clean base and is tracked by bob-cli-18x. No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-18w.1.12](bob-cli-18w.1.12.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.2](bob-cli-18w.1.2.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.5/README.md) | [bob-cli-18w.1.5](bob-cli-18w.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e6f1dc9`](https://github.com/bobs-org/bob-plugins/commit/e6f1dc98a7c64e662f9f2724933cff1b6fbdeb7d) | feat(copy-card): name requirements and reject duplicate block IDs across case variants | [bob-cli-18w.1.5](bob-cli-18w.1.5.md) | 2026-12-27 16:35:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.5/README.md

<!-- sase:referenced-by:end -->
