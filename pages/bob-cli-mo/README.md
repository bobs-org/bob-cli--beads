# Bead: bob-cli-mo — Writing highlights scans hold bob\_sync.lock for the whole 80–300 s scan even with nothing to write

[Bead Pages](../README.md) / bob-cli-mo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1da--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1da.md) · **Size:** large
**Created:** 2026-11-17 07:54:29 EST · **Closed:** 2026-11-17 19:11:45 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9c.1][1] | 9c.1 is the lock-hold this bead would narrow while preserving the PDF-without-ref-note guarantee |
| related | [bead:bob-cli-mm][2] | adjacent schema-save latency work; mm attributes CLI stages, this bead shortens scan lock hold |
| related | [bead:bob-cli-ne][3] | Narrowed the writing scan's bob_sync.lock window in the same scan_library/planning path a per-PDF cache would change |
| related | [plan:202611/schema_save_lock_wait.md][4] | filed from that plan's scan_followup=file branch after plugin-side lock wait landed |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9c/bob-cli-9c.1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mm/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ne/README.md
[4]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/schema_save_lock_wait.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Make writing `bob highlights scan` / `bob ref scan` take `bob_sync.lock` only when intake or writes exist. Plan the library without the maintenance lock, then acquire `bob_sync.lock` (then `scan.lock`) for the write phase, with guarded re-validation so vault-sync still cannot push a library PDF without its ref note.

The current work is plugin-only: album and bank schema saves retry on decoded `lock_busy` for up to 10 minutes. Narrowing how long a writing highlights scan holds `bob_sync.lock` is a bob-cli lock-protocol change in `scan_library`, outside that plugin retry.

\## Problem

Writing highlights scans hold `bob_sync.lock` for the whole 80–300 s scan even with nothing to write.

`scan_library` in `src/native/highlights_ref/sync.rs` takes the vault-maintenance lock (`acquire_scan_maintenance_lock`) and then `scan.lock` *before* the pre-scan hook, xlib intake, and parallel planning of every library PDF. Dry runs take neither lock. Writing scans hold both until the function returns, including the common `writes: none` path.

That hold is the bob-cli-9c.1 contract: every writing `bob ref scan` takes `bob_sync.lock` before `scan.lock` and holds both through intake and note writes, so vault-sync cannot push a library PDF without its ref note. `lock_busy` names the maintenance lock path. Preserve that guarantee and the `bob_sync.lock` → `scan.lock` order, or justify a new order.

\## Evidence

- Mac `bob-highlights-sync` cron (`:00/:15/:30/:45`) runs a writing `bob highlights scan`. `~/.local/state/cron/bob-highlights-sync.log` shows each run lasting 78–307 s even with `writes: none`. The 2026-11-17 07:00 screencast run went 07:00:00–07:01:32 while an album Schema Card save hit `lock_busy`.
- `host_catalog::run_locked` (`src/native/host_catalog/txn.rs`) waits 3 s (`LOCK_WAIT`) then returns JSON `lock_busy`. Every 3 s-budget writer fails for the whole scan window: album and bank updates, themes, relation labels, attachments, periods, task move.
- Plugin spawn timeout is 20 s (`BOB_SPAWN_TIMEOUT_MS`). Lengthening bob's wait past the longest scan is unsafe: killing bob after it took the lock is an unknown outcome. Plugin-side retry (plan:202611/schema_save_lock_wait.md) waits out contention; it does not shorten the scan hold.

\## Design constraints

- Preserve the 9c.1 guarantee: vault-sync must not push a library PDF without its ref note.
- Preserve `bob_sync.lock` → `scan.lock` order, or justify a new order.
- Likely direction: lock-free planning, then take the lock only when intake or writes exist, with guarded re-validation of the plan before write.

Related: closed phase bob-cli-9c.1 (the lock-hold that this would narrow); ready feature bob-cli-mm (schema save latency attribution, a different trim).

---

\## Feature proposal

Make writing `bob highlights scan` / `bob ref scan` take `bob_sync.lock` only when intake or writes exist. Plan the library without the maintenance lock, then acquire `bob_sync.lock` (then `scan.lock`) for the write phase, with guarded re-validation so vault-sync still cannot push a library PDF without its ref note.

The current work is plugin-only: album and bank schema saves retry on decoded `lock_busy` for up to 10 minutes. Narrowing how long a writing highlights scan holds `bob_sync.lock` is a bob-cli lock-protocol change in `scan_library`, outside that plugin retry.

## Notes

[2026-11-18T00:11:45Z · bob-cli-mr.land--2] T1 scan narrow-lock lifecycle verified: unlocked full-library planning with membership-as-discovery, no-work scans avoid both locks, bob_sync.lock then scan.lock order preserved, protected intake with hook-once, bounded retries, shared human/JSON path, coordinated per-PDF execution. Coherent pre-planning read-set snapshot (membership, TextBundle text.md/text.markdown, nested source assets, dest asset trees, audio, vault Markdown, config, archive metadata) with after_snapshot pause and fail-closed read_set_changed including image-note HOME sources and dest-stale scan_failed without source retry; invocation date pinned once. Tests: scan_plan 17 passed, scan_interleave 29 passed, just check exit 0 in 9m34s monitor gdhhc69wnptx after image-note snapshot and records tidy catalog wiring from intervening cfc3177c. Existing refs 3236ceef, 6c409ab2, 0e83df4c, da13fee3; repair uncommitted until host commit so no new SHA cited.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mo: Writing highlights scans hold bob_sync.lock for the whole 80–300 s scan even with nothing to write [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1da--code][1] | Confirm the new scan-lock follow-up is ready with related links | 1 |
| read-by | [agent:bob-cli-mr.land--2][2] | Need mo scope for T1 closeout | 1 |
| read-by | [agent:bob-cli-nb.land][3] | Check whether lock-window epic already added a per-PDF unchanged-skip cache for ref scan | 1 |
| read-by | [agent:research.8a.cld][4] | Prior work on ref scan cost and incremental scan, to cite and avoid duplicating in the Highlights cmd+S research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1da.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nb.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8a.cld/README.md

<!-- sase:referenced-by:end -->
