# Bead: bob-cli-bm — bob-ledger-tools Stats fetch service drops pending waiters, spawns bob stats on every cache hit, and revalidates hidden views every ~3 s

[Bead Pages](../README.md) / bob-cli-bm

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2f.final` · **Size:** medium
**Created:** 2026-10-24 15:40:24 EDT · **Closed:** 2026-10-24 19:00:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6n][1] | Both concern the cost of bob stats runs; 6n speeds up each run, while this bug cuts redundant runs from the plugin |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6n/README.md

<!-- sase:links:end -->

## Description

\## Proposed fix

1. Replace the single `statsPendingFetch` slot with a per-key in-flight map and a FIFO of distinct pending keys, run one at a time. Every waiter settles with its own key's result, or with an explicit cancellation.
2. Make cache hits freshness-aware: spawn only when the entry is dirty (a change counter advanced since `fetchedAt`) or older than a bound.
3. Stamp a change generation when a fetch starts. If a change arrives mid-fetch, publish the result as possibly stale and schedule exactly one follow-up.
4. Gate revalidation on visibility: an `IntersectionObserver` reports the view in view, the document is visible, and the leaf is shown. Hidden views keep a dirty flag and refresh when shown.
5. Tests in `scripts/test-ledger-tools-stats-data.cjs`: A/B/C waiters all settle; a warm remount spawns nothing; a hidden view spawns nothing on a vault change.

Context: the consolidated research recommends exactly these fixes as phase 1 of the daily-note Day strip (§5.7). They are worth doing even if the strip is never built.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/236-plugin-stats-data.js (apiStatsFetch, statsCacheSet, scheduleStatsRevalidate) and 238-plugin-stats-block.js (setupStatsBlock, revalidateStatsBlocks)`

Read at bob-plugins `1202c6a`, `plugins/bob-ledger-tools/src/236-plugin-stats-data.js`. cdx also reproduced defect 1 with the real built plugin API and a mocked `statsSpawnFetch` (research `202610/daily_note_day_strip/daily_note_day_strip__cdx.md` §6).

1. **Lost waiter** (`apiStatsFetch`, ~lines 655-678). Start a fetch for key A, so it is in flight. While A is in flight, request an uncached key B, then an uncached key C. B's request creates `statsPendingFetch = {opts:B, waiters:[resolveB]}`. C's request sees a different pending key and replaces `statsPendingFetch` with a fresh object, which drops `resolveB`. When A finishes, only C launches and resolves. **B's promise never settles.** Harness result: A and C spawned, C settled, B unsettled after both completed.
2. **Every cache hit spawns.** With no flight in progress, `launch(...)` runs even when `cached` is present. `fetchedAt` is written in `statsCacheSet` (~line 611) but never consulted, so every remount or repaint of a cached view starts a full `bob stats show -a` vault pass.
3. **Background views revalidate on any change.** `setupStatsBlock` (238:57-80) routes every `metadataCache` `changed` event, and every vault create, delete, or rename, into `scheduleStatsRevalidate` (236:765-802). That is a 3 s *throttle* (the first event arms the timer; later events are dropped, not debounced). When it fires, `revalidateStatsBlocks` dims every view in `statsBlockViews` (`.bob-stats-revalidating`, 0.55 opacity) and spawns `bob stats`. Views stay in the set while their leaf is open, including a background `dash_stats` tab.

Minimal check for 3: open `dash_stats` in a tab, switch to a daily note, and type. A `bob stats` child runs about every 3 s for as long as edits continue.


- **Defect 1:** any Stats view waiting on the dropped key keeps its skeleton until something else repaints it. It becomes likely as soon as more than one Stats consumer requests different keys at once, such as page range switching, or the proposed daily-note Day strip with several daily notes open.
- **Defects 2 and 3:** an open `dash_stats` tab re-runs a full vault pass (about 190 ms on the MacBook, 0.4–0.6 s on a loaded apollo) every ~3 s of editing anywhere, all day, and flickers the page's opacity. This is battery and CPU cost with no visible benefit while the page is hidden.

All three are prerequisites for putting any Stats rendering on the daily note.

## Notes

[2026-10-24T23:00:53Z · bob-cli-bp.land] Landing bob-cli-bp verified all three defects are fixed at bob-plugins af1e691+: (1) per-key in-flight map + FIFO of distinct pending keys (cap 8, explicit cancellation) — test 'A in flight, B then C settle with own reports'; (2) cache hits spawn only when dirty (change generation or 10 min age) — tests 'warm remount ... spawns nothing', 'change bump makes the next hit spawn exactly once', 'change during a flight leaves the stored entry dirty'; (3) revalidateStatsBlocks gates on visibility with needsRevalidate flush — tests 'hidden views never spawn', 'background tabs never spawn until the tab is visible again'. Full bob-plugins npm test 3648/3648 green.

## References

- file:explicit:eb417435cf900160239f5b2f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bm: bob-ledger-tools Stats fetch service drops pending waiters, spawns bob stats on every cache hit, and revalidates hidden views every ~3 s [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-bp.land][1] | Check whether bob-cli-bp fetch-service phase resolved this task | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bp.land/README.md

<!-- sase:referenced-by:end -->
