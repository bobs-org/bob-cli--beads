# Bead: bob-cli-z0.12 — Shared SnapshotService in bob-ledger-tools

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.12` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_service: move the write service out of bob-articles into a shared SnapshotService fed by one cached background `bob snapshots list -f json`, with capability gating, refresh triggers, album pre-flush, and zero spawns from paint.

## Dependencies

- **Blocks:** [bob-cli-z0.13](bob-cli-z0.13.md) ◐ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.14](bob-cli-z0.14.md) ◐ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.8](bob-cli-z0.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.12/README.md) | [bob-cli-z0.12](bob-cli-z0.12.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.2][1] | see sibling phase statuses to avoid conflicting edits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md

<!-- sase:referenced-by:end -->
