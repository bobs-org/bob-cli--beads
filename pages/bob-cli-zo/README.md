# Bead: bob-cli-zo — bob ref create keep-first on a 76-record album adds ~0.9 s: print projection rebuilds the vault index per record

[Bead Pages](../README.md) / bob-cli-zo

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:19:35 EST

## Description

\## Bug

- **Location:** `SourceStore::vault_notes() (fresh VaultNotes/VaultLinkResolver per call) on the reading_copy::print / bob ref create projection path; src/native/highlights_ref/create.rs`

Proposed by bob-cli-z0.8 (note #3) and bob-cli-z0.16 (note #7), triaged by the bob-cli-z0 land agent. Outside a RequestScope each resolver walks the vault again (75 full walks for sase_blog_zettel). z0.8 scoped capture_source_set to one index per pass (album capture 2.1 s -> ~0.5 s), but the print projection does not hold the scope. z0.16 used seven alternating fresh scratch Git pairs on the real blog v11 sources, up to a forced first XeLaTeX failure. The median paired delta of 02f9dc3 vs the installed 36c7ed8 was +912 ms for the album (budget +500) and +150 ms for the project (budget +200); a measurement under concurrent build load gave +1181/+223. Fix: hold one RequestScope around plan_snapshot/print projection, or let SourceStore own one shared resolver index. Then remeasure on an idle host, separating publish/Git cost from projection.

Every default bob ref create of a large album is ~1 s slower than the epic budget allows, and album reading-copy prints from bob snapshots keep pay the same walks.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zo: bob ref create keep-first on a 76-record album adds ~0.9 s: print projection rebuilds the vault index per record [open]"]
```
