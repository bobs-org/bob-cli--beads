# Bead: bob-cli-16u.1.6 — Vault-sync marker and task-change facts

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.6` · **Size:** medium
**Created:** 2026-12-25 10:16:20 EST · **Closed:** 2026-12-25 13:19:03 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

signals: in bob-cli, touch one marker file when a sync changes an agent's task, and let agent notes carry sparse facts about sent, read and missed task changes.

## Notes

[2026-12-25T18:18:56Z · bob-cli-16u.1.6] Contract for later phases. MARKER: ${XDG_STATE_HOME:-~/.local/state}/bob-cli/agent-tasks-changed, an empty file whose mtime moves when a vault sync on a machine in agents.machines brings in a changed task with #agent or an agent link; the push comes after the touch, and local edits never touch it. `bob vault-sync status -j` has agent_task_marker {path, touched_at, enabled}. FACTS: sparse agent-note keys task_changes_sent, task_changes_at, task_changes_read_at, task_changes_state (sent|read|blocked|missed), task_changes_missed, task_changes_reason, task_block_changed. Set with `bob agents update -O dispatch` options of the same name with dashes (--task-changes-sent ...); 0, an empty value or false clears; no timeline entry; list and show JSON have every key, null when unset. A reason needs state blocked or missed after the update, else invalid_value; any other state clears it. REASON CODES: attachment_not_found, attachment_too_large, attachment_unsupported, destination_changed, needs_update, other, private_link, private_note, store_unavailable, store_unknown, task_unavailable. A host with an older bob rejects the options as a usage error (exit 2). Documented in docs/agents.md#task-changes and docs/vault-git-sync.md#agent-task-marker.

[2026-12-25T18:19:03Z · bob-cli-16u.1.6] Marker and agent-note facts are in, with docs. Verified after updating to origin/master 77eacbfde: sase tool run check passed (fmt, clippy, all Rust tests) and bob-docs check passed. New CLI tests on scratch vaults show that a nested requirement edit, a new or removed #agent, a merge, a whole-note fallback, a completed interrupted fast-forward and a push retry touch the marker; a lane change on a task without an agent, an unchanged sync, a first sync, a refused merge, own edits and unlisted machines do not; a marker that cannot be touched only warns. The facts round-trip, clear, add no timeline entry, and an identical update writes nothing. Not tried on the live vault or with a real dispatch loop.

## Dependencies

- **Blocks:** [bob-cli-16u.1.10](bob-cli-16u.1.10.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16u.1.11](bob-cli-16u.1.11.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16u.1.9](bob-cli-16u.1.9.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.6/README.md) | [bob-cli-16u.1.6](bob-cli-16u.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ba39a3b`](https://github.com/bobs-org/bob-cli/commit/ba39a3ba3dae0dcebd28bdf8d2af15ac2ee03851) | feat(agents): signal task changes from vault sync and record them on agent notes | [bob-cli-16u.1.6](bob-cli-16u.1.6.md) | 2026-12-25 13:20:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.14][2] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.6][3] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-16u.1.8][4] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][5] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
