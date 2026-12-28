# Bead: bob-cli-18w.1.7 — bob task demote

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.7` · **Size:** medium
**Created:** 2026-12-27 13:49:18 EST · **Closed:** 2026-12-27 19:02:27 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

demote-cli: add the bob task demote command with preview, JSON report, guarded writes, completion, docs, and a two-machine sync test.

## Notes

[2026-12-28T00:02:27Z · bob-cli-18w.1.7] Implemented bob task demote with preview, JSON undo information, guarded ordered writes, completion, and docs. Verified 67 demote vectors, split round trips, unchanged notes after reconcile, scoped commits, and two-clone sync for compatible edits, new links, and logged conflicts that resolve when either form is restored. Ran docs-gen and docs-check (450 passed) and sase tool run check (90e4ef9ac6626627b81d01028049fefc, 18,634 passed, 6 ignored). No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-18w.1.11](bob-cli-18w.1.11.md) ◐ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.6](bob-cli-18w.1.6.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.8](bob-cli-18w.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.7/README.md) | [bob-cli-18w.1.7](bob-cli-18w.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`04b1df0`](https://github.com/bobs-org/bob-cli/commit/04b1df0f3bff05f1058c6f5f6dbc09bdf3288399) | feat(tasks): bring a task back to its row with bob task demote | [bob-cli-18w.1.7](bob-cli-18w.1.7.md) | 2026-12-27 19:03:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.7][1] | Confirm acceptance criteria and any new phase notes before final verification | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.7/README.md

<!-- sase:referenced-by:end -->
