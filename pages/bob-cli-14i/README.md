# Bead: bob-cli-14i — sase lsp refreshes an expired catalog inside the completion request, so one menu reply every 30 s is late

[Bead Pages](../README.md) / bob-cli-14i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 09:29:18 EST

## Description

Proposed by `bob-cli-133.1.6` (note #2). The bob-cli-133.1 land agent reproduced it and found the cause.

**Root cause.** In sase-core, `entries_for_completion` and `snippets_for_completion` (`crates/sase_macro_lsp/src/server/completion.rs`) await a full catalog refresh inside the completion request once the cached catalog is older than `CACHE_TTL`, 30 s (`catalog_cache.rs`). They do this even when usable entries are cached. The first request after each expiry pays for the refresh.

**Likely fix.** Answer from the cached entries at once and refresh in the background. Keep the awaited refresh for a missing catalog, an explicit refresh and a changed snippet file.

---

\## Bug

- **Location:** `sase-core crates/sase_macro_lsp/src/server/completion.rs entries_for_completion and snippets_for_completion`

Open `sase-block://capture/1?bob_block=1`, then send one `didChange` and one automatic completion for `%` or `%m` every 300 ms for 45 s. On athena (installed server, 2026-12-23) two concurrent runs of 149 requests each gave p50 2.6 and 3.0 ms, p95 4.7 and 5.4 ms, and exactly one late reply each, 43 and 48 ms, both 30.3 s in.


On the Mac the phase saw the same single late reply (71 ms) at 30 s. People pause longer than 30 s between menus, so about 6 of 100 first menu opens in the Capture panel were 60 ms or more late. That alone keeps first-open p95 near its 100 ms budget instead of near 60 ms. Obsidian uses the same server.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14i: sase lsp refreshes an expired catalog inside the completion request, so one menu reply every 30 s is late [open]"]
```
