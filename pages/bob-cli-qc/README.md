# Bead: bob-cli-qc — bob task merge into a requirement-owning task files copied notes outside the Notes drawer, leaving tidy debt

[Bead Pages](../README.md) / bob-cli-qc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-q4.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q4.land.md) · **Size:** medium
**Created:** 2026-11-26 05:56:18 EST · **Closed:** 2026-11-28 09:12:40 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-q4.13][1] | The settle acceptance suite that found the merge tidy debt and covers only requirement-less merges |
| related | [bead:bob-cli-rt][2] | Same task_block_layout zone rules; the merge-into-task change that resolves qc also runs the first-req scoop this bug corrupts |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-q4/bob-cli-q4.13.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rt/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/task_merge/containers.rs::task_container`

Proposed by bob-cli-q4.13 (PROPOSED FOLLOW-UP #1), triaged by the bob-cli-q4 land agent.

Root cause: `task_container` in `src/native/task_merge/containers.rs` picks the insertion offset as `capture::first_direct_managed_log_start(..)` or the destination's `block_end`. It never consults the requirement-aware note slot from `task_block_layout` (the Notes drawer end on a requirement-owning task; see docs/task-requirements.md and the q4.12 note_home layout vectors in tests/fixtures/task_reqs/layout.json). So `bob task merge SRC DEST` (without `-D`) into a destination that owns requirements files the copied content as loose task-level notes after the reqs, and a follow-up `bob task tidy --dry-run` plans a NOTES-filing move for that task.

Repro: in a temp vault, create an area note whose `## Tasks` has a destination task with one requirement child (`- [ ] req`), plus a source task with a note child. Run `bob task merge <src> <dest>` without `-D`, then `bob task tidy --dry-run -f json`: tidy plans one move filing the merged note into the destination's Notes drawer. The bob-cli-q4.13 acceptance suite (tests/cli/settle_acceptance.rs) only covers merge between requirement-less tasks for this reason.

Fix direction: route the task container's note insertion through the same requirement-aware note slot other writers use (task_block_layout note_home / ensure-Notes-drawer), or document `-D` as required for requirement-owning destinations. Add a CLI fixture asserting tidy plans nothing after merge into a requirement owner.


Every merge into a requirement-owning task leaves tidy debt (a layout-contract violation) that only an explicit `bob task tidy` repairs; reconcile never tidies, so the misfiled note stays until then.

## Notes

[2026-11-28T14:12:40Z · 1hq--code] merge_into_req_owning_task_leaves_task_tidy_with_no_changes verified bob task tidy -f json reports zero changes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qc: bob task merge into a requirement-owning task files copied notes outside the Notes drawer, leaving tidy debt [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1hq--code][1] | Confirm the merge/tidy regression bead and its resolution context before closing it after verification | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hq.md

<!-- sase:referenced-by:end -->
