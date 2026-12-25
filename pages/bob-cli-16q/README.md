# Bead: bob-cli-16q — Printed track pages list an area-walk album's records by title, not in area order

[Bead Pages](../README.md) / bob-cli-16q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15o.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 08:32:42 EST

## Description

`printed_walk_order` (`src/native/albums/walk.rs`) passes no areas to `project_grouped_walk`. `bucket_area_members` then puts every record in the "needs" group, so a printed album that walks by `area` orders its track members by title. `bob albums sync` passes the areas (`tracks_sync.rs`) and writes the same track pages in area order.

It needs an album without prose that walks by `area` and declares `tracks:`. No album in the live vault is one today (`podcasts` and `quotes` walk by area and declare no tracks), so nothing is wrong yet.

Read from the code by bob-cli-15o.1.2 (note #1) and confirmed in the code by the bob-cli-15o.1 land agent; nobody has printed such an album. Root-field albums are right, because the printed bundle carries the vault's roots. Carrying the area order the same way should fix it. Keep the edition digests of existing prints unchanged.

---

\## Bug

- **Location:** `src/native/albums/walk.rs printed_walk_order`

From the code, not run: print an album without prose that walks by area and declares tracks; compare its track members with the pages bob albums sync writes.

A printed track page and its stored page would disagree. No live album has both an area walk and tracks today.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16q: Printed track pages list an area-walk album's records by title, not in area order [open]"]
```
