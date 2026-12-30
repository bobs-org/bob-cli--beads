# Bead: bob-cli-1ax.1.3 — Marks on picker and similar-task rows

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.3` · **Size:** medium
**Created:** 2026-12-29 23:10:15 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

pickers: add agent marks to capture-complete and capture-related task rows from cached facts, with no extra task note reads per row.

## Notes

[2026-12-30T12:34:20Z · bob-cli-1aq.1.1] From bob-cli-1aq.1.1: task rows now carry an optional `agent_ids` (strings, best first, omitted when empty). It is on every `capture-complete` task candidate, on the task rows of `block_id.goto.rows`, on `move_choice` rows and on Pull-In rows. The contract is "Find a task by its agent" in docs/agents.md, with vectors in tests/fixtures/task_agent_ids/vectors.json. When `agent_ids` is present it supersedes this epic's low-priority label search; keep that only for older replies. A label never supplies IDs, and mark eligibility never filters them. Bob now has one cache of agent note facts, `agent-note-facts` (src/native/task_agent_ids.rs, docs/develop/vault-cache.md): extend it and bump its schema instead of adding a second. `dependency-task-facts` v4 caches each task line's agent link targets and aliases, before display cleanup. On an ID match the ID follows the robot and takes the place of `@machine`; without a live robot the app shows a plain robot and the ID. Commit: the one with `Bead: bob-cli-1aq.1.1` on bob-cli master.

## Dependencies

- **Depends on:** [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.7](bob-cli-1ax.1.7.md) ◐ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.3.md) | [bob-cli-1ax.1.3](bob-cli-1ax.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.1][1] | Confirm it is still open before leaving the agent_ids contract | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.1/README.md

<!-- sase:referenced-by:end -->
