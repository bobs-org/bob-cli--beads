# Bead: bob-cli-1ax.1.3 — Marks on picker and similar-task rows

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.3` · **Size:** medium
**Created:** 2026-12-29 23:10:15 EST · **Closed:** 2026-12-30 12:21:37 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

pickers: add agent marks to capture-complete and capture-related task rows from cached facts, with no extra task note reads per row.

## Notes

[2026-12-30T12:34:20Z · bob-cli-1aq.1.1] From bob-cli-1aq.1.1: task rows now carry an optional `agent_ids` (strings, best first, omitted when empty). It is on every `capture-complete` task candidate, on the task rows of `block_id.goto.rows`, on `move_choice` rows and on Pull-In rows. The contract is "Find a task by its agent" in docs/agents.md, with vectors in tests/fixtures/task_agent_ids/vectors.json. When `agent_ids` is present it supersedes this epic's low-priority label search; keep that only for older replies. A label never supplies IDs, and mark eligibility never filters them. Bob now has one cache of agent note facts, `agent-note-facts` (src/native/task_agent_ids.rs, docs/develop/vault-cache.md): extend it and bump its schema instead of adding a second. `dependency-task-facts` v4 caches each task line's agent link targets and aliases, before display cleanup. On an ID match the ID follows the robot and takes the place of `@machine`; without a live robot the app shows a plain robot and the ID. Commit: the one with `Bead: bob-cli-1aq.1.1` on bob-cli master.

[2026-12-30T16:12:22Z · bob-cli-1ax.1.3] PROPOSED FOLLOW-UP: Open-first picker payloads are over the 300 KB budget — already over on the base (&, ~ 322 KB; (( 353 KB) and tracked by bob-cli-12i; agent marks add about 9 KB (59 marked rows of 744), so (( is now 362,351 bytes.

[2026-12-30T17:19:16Z · bob-cli-1ax.1.3] VERIFIED: open task rows in every capture-complete task picker and in capture-related carry the agent mark, on the bob-cli-1aq.1.1 cache (agent-note-facts v2, dependency-task-facts v5). Unchanged warm inputs open 0 agent notes; a changed one opens once. sase tool run check (95d0b47a, 7,210 passed) and just docs-check pass on da0cc5ce4 plus this change. Release A/B on apollo passes the 20% p95 gate with a control (docs/develop/capture-performance.md#picker-marks). Mac latency not measured.

[2026-12-30T17:21:37Z · bob-cli-1ax.1.3] Closed by explicit `sase stitch create -B close` after create_commit landed 7e1173acd ("feat(capture): show agent marks on task picker and similar-task rows"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-1ax.1.3` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.7](bob-cli-1ax.1.7.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.3/README.md) | [bob-cli-1ax.1.3](bob-cli-1ax.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7e1173a`](https://github.com/bobs-org/bob-cli/commit/7e1173acd9e669513fc2a556c70e0c42e8b247cb) | feat(capture): show agent marks on task picker and similar-task rows | [bob-cli-1ax.1.3](bob-cli-1ax.1.3.md) | 2026-12-30 12:20:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.1][1] | Confirm it is still open before leaving the agent_ids contract | 3 |
| read-by | [agent:bob-cli-1aq.1.land][2] | Check marks phase integration with agent_ids | 1 |
| read-by | [agent:bob-cli-1ax.1.3][3] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.3.md

<!-- sase:referenced-by:end -->
