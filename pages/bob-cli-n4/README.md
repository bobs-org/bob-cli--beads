# Bead: bob-cli-n4 — Clean up legacy provenance keys on record notes (lid, source\_\*, recur\_id, zorg\_id)

[Bead Pages](../README.md) / bob-cli-n4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ms.land` · **Size:** large
**Created:** 2026-11-17 22:17:05 EST

## Description

\## Feature proposal

Decide which legacy provenance frontmatter keys on record notes (eat records' lid and source_*, subscriptions' recur_id, zorg_id) are still needed, then migrate or drop them with a guarded, committed bob operation (dry-run first) and update album legacy declarations, so the record sheet's 'N other properties' fold shrinks to real data.

plan:202611/record_card.md lists provenance-key cleanup as out of scope; the Record Card only renders those keys read-only in its fold.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-n4: Clean up legacy provenance keys on record notes (lid, source_*, recur_id, zorg_id) [ready]"]
```
