# Bead: bob-cli-3e — ledger-tools reads task\_refresh with getCache({path}) / getCache(file), so note-level freshness intervals never apply in Obsidian

[Bead Pages](../README.md) / bob-cli-3e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.39.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.39.cld/README.md) · **Size:** small
**Created:** 2026-10-01 16:42:46 EDT · **Closed:** 2026-10-01 20:00:50 EDT

## Description

bob-ledger-tools (bob-plugins @ d4197f7): the freshness note-interval lookup reads frontmatter with `this.app.metadataCache.getCache({ path: key })` (plugins/bob-ledger-tools/main.js ~7322), and `refreshFreshnessForChangedFile` uses `getCache(file)` with a TFile (~7851). Obsidian's `MetadataCache.getCache(path: string)` takes a path string, so both calls look up a non-string key and return null. The per-note `task_refresh` override (docs/freshness.md §2, interval precedence) therefore never applies on the plugin side, while Rust `bob freshness` honors it. dash/rotten buckets and `bob freshness list` would then disagree for any note that sets `task_refresh`. The other plugins use `getFileCache(file)`. The test stub (scripts/test-ledger-tools-freshness.cjs ~648) accepts objects, so tests pass. It is latent today: no top-level vault note sets `task_refresh` yet. But the freshness research recommends one (for example 14 on sase.md), and the per-note READY cap design reuses this frontmatter-read pattern for `ready_cap`.

Found while researching the per-note READY cap (research:202610/per_note_ready_cap_crowded_notes__cld.md).

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/main.js note task_refresh lookup (~7322) and refreshFreshnessForChangedFile (~7851)`

Add `task_refresh: 30` to a note's frontmatter whose Ready tasks were stamped 8–29 days ago. `bob freshness list` treats them as FRESH (note interval 30), but in Obsidian `api.freshness.bucket(task)` still returns "rotten" (default 7-day interval), so they drop out of dash READY and show in rotten.md. Code: main.js ~7322 `getCache({ path: key })` and ~7851 `getCache(file)`; the fix is `getCache(path)` / `getFileCache(file)`, plus a stub that only accepts strings.


Any note that sets task_refresh gets the default interval in Obsidian (dash READY/NEW/ROTTEN, rotten.md, status bar) but its own interval in bob freshness, so the two review surfaces disagree. Latent until a note sets task_refresh.

## Notes

[2026-10-02T00:00:50Z · bob-cli-3f.land] Fixed by epic bob-cli-3f phase ledger-api (bob-cli-3f.3), bob-plugins 03fbd18, bob-ledger-tools 1.15.0: a shared noteFrontmatter(pathOrFile) / noteFrontmatterFor helper resolves a TFile with vault.getAbstractFileByPath and reads metadataCache.getFileCache(file). noteFreshnessRawFor, refreshFreshnessForChangedFile, and the noteReady eligibility cache all read through it; no production getCache({path}) or getCache(file) calls remain. The test stubs now accept only path strings for getCache and only file objects for getFileCache (test-ledger-tools-freshness.cjs, test-ledger-tools-note-ready.cjs). The regression test 'task_refresh applies through the shared reader' shows task_refresh: 30 now applies. Land agent reran npm test on bob-plugins master ede89d3: 1185/1185 pass.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3e: ledger-tools reads task_refresh with getCache({path}) / getCache(file), so note-level freshness intervals never apply in Obsidian [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-3f.land][1] | Epic landing step 2: close 3d/3e if fixed by bob-cli-3f | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3f.land/README.md

<!-- sase:referenced-by:end -->
