# Bead: bob-cli-4x — Migrate zorg-era reading records outside ref/ into the reference library

[Bead Pages](../README.md) / bob-cli-4x

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4w.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4w.land.md) · **Size:** xlarge
**Created:** 2026-10-07 00:29:39 EDT · **Closed:** 2026-10-07 20:43:59 EDT

## Description

\## Feature proposal

Migrate the zorg-era reading records that live outside `ref/` into the reference library, as a separate Bryan-reviewed epic (the research's Phase 5). Proposed by phase bob-cli-4w.11 (note #2) of epic bob-cli-4w, recorded by bob-cli-4w.land.

`bob ref doctor` now counts these records live: on athena (release build e3e69df, 2026-10-06) the coverage row reported about 424 unindexed `status::` records, led by work_ref.md (75) and nvim_ref.md (69). The research counted about 425. Until they move, `bob ref find` / `list` cannot see that reading history, and every JSON envelope's `coverage.scope` has to say so. The counting rules (`src/native/ref_library/coverage.rs`) give the migration a ready-made inventory: lines matching `^\s*[*-] status::\s*(UNREAD|COLLECT_FLEETING_NOTES|REVIEW_FLEETING_NOTES|REVIEW_LIT_NOTES|READ|ABANDONED|BOOK)\b` outside the ref dir, owned by the nearest less-indented `^z-…` list line, minus records already mirrored into `ref/` (same `source_block` + `source_path`). The design needs Bryan's review: where each record lands (`ref/ai/` like the existing 282 legacy migrations, or per-topic), how the legacy_status mapping and dedupe against existing ref notes work, and what happens to the source hub lines.


Epic bob-cli-4w's plan lists "Migrating zorg records" under Out of scope, and its research adopts "Migrating the zorg-era records is a separate epic". It is a bulk vault write over hundreds of records, which needs Bryan's review rather than landing inside a read-only library epic.

## Notes

[2026-10-08T00:43:59Z · bob-cli-5k.7.1.land] Closed by epic bob-cli-5k.7.1 after the live migration. Vault commit 36bf2172f018095d8cb2330810cf6588ed02ed95 ("bob ref migrate-zorg: 424 records into 322 notes under ref/zorg") is ~/bob HEAD: 322 files, all under ref/zorg/**, worktree clean. Installed bob reports `coverage: ok (no unindexed zorg-era reading records outside ref/)`, library 935 notes, diagnostics still only the two pre-existing ref/ai opaque_url rows. `bob ref migrate-zorg` reports 0 to migrate (already migrated 706 = 282 precedent + 424). Rollback: check `bob vault-sync status --json` shows no sync running, then `git -C ~/bob revert --no-edit 36bf2172f018095d8cb2330810cf6588ed02ed95`, then `bob vault-sync`.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4x: Migrate zorg-era reading records outside ref/ into the reference library [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5k.7.1.land][1] | Need whether the zorg coverage bead was closed by this migration | 1 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 2 |
| read-by | [agent:research.0e.grk][4] | Need compact status of the ten highest-impact candidates before ranking | 1 |
| read-by | [agent:research.0e.mus][5] | research audit for impact ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5k.7.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md

<!-- sase:referenced-by:end -->
