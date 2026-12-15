# Bead: bob-cli-d1 — decisions:open-pdf-writes-are-coordinated omits batch-15 rename/move, id-stamp, and create --force coordination

[Bead Pages](../README.md) / bob-cli-d1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md) · **Size:** small
**Created:** 2026-10-27 02:48:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-az][1] | az implemented the coordination the record does not yet describe |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-az/README.md

<!-- sase:links:end -->

## Description

Found by the batch-15 lander. The epic plan (plan:202610/backlog_batch15_vault_safety_pdf_moves_and_red_gates.md, open-pdf-move-coordination) asked for a memory follow-up if decisions:open-pdf-writes-are-coordinated became inaccurate. No phase recorded one.

Batch 15 widened coordination beyond what the record states:
- **Applies to:** the record lists only `ref scan`, `ref sync`, and create-time ingest. It does not list:
  - `bob ref rename`/move (1e923594), now one coordinated transaction using `coordinate_moving_write` with NSFileCoordinatorWritingOptions ForMerging|ForMoving plus itemAtURL:willMoveToURL:/didMoveToURL: and an inverse move for rollback;
  - the id stamp repair;
  - `create --force` and the other public PDF writers, which run through the guarded publish boundary (22882a7d, 0971ad56; highlights_ref/publish.rs).
- **Bob Mac Capture:** dropped the rename card's "Close the PDF in Highlights first." hint (9db33a6) on the strength of this coordination.

The claim itself still holds, since merging stays part of every coordinated write. What the record lacks is the move design (move notifications, hold and rollback semantics) and the wider scope.

Decision records are immutable. The likely remedy is a new decisions strand for coordinated reference moves and guarded publication that partly supersedes this one, rather than an in-place edit. Route through /sase_memory_write with Bryan's authorization.

---

\## Memory update

- **Path:** `decisions/open-pdf-writes-are-coordinated.md`

Record (as a new decisions strand that partly supersedes this one) that ref rename/move coordinates with ForMerging|ForMoving plus will/didMoveToURL and inverse-move rollback, and that the id stamp and create --force/public PDF writers go through the guarded publish boundary under highlights.coordinate_pdf_writes; widen Applies-to accordingly.

## Notes

[2026-10-27T10:05:53Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land] SCOPE EVIDENCE (batch-16 lander, per plan:202610/backlog_batch16_mac_build_orphan_refs_archive_moves_plugin_guards.md archive-move-presenter): decisions:open-pdf-writes-are-coordinated now also omits the annotated-overwrite archive move. bob-cli e557b021 runs an annotated 'bob ref create --force' overwrite inside one bounded coordinate_explicit_pdf_move_with scope (ForMerging|ForMoving) from the live PDF to its preflighted ref_history/...__annotated.pdf. The forward archive rename sends itemAtURL:willMoveToURL:/didMoveToURL: (MoveContext::move_forward), and an in-accessor rollback sends the inverse move (move_back). Independent crash recovery (PlatformReverseCoordinator) uses a fresh coordinate_moving_write from archive to live and rechecks both hashes inside the accessor. Unannotated overwrites stay on a merging write. Native NSDocument evidence (bob-cli CI on c2b69089 and scratch run 40484462394): after the notified forward move the open document follows the archive and later saves land there while the replacement stays unchanged; after rollback or notified reverse, later saves land on the live path. The merging-only reverse control made a later save recreate the archive and leave the live path missing. Fold this into the same new partly-superseding decisions strand. Memory edits still need Bryan's authorization through /sase_memory_write.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-d1: decisions:open-pdf-writes-are-coordinated omits batch-15 rename/move, id-stamp, and create --force coordination [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][1] | Lander: verify target task scope and notes before closing or routing evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
