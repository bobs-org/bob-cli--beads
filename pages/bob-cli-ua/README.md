# Bead: bob-cli-ua — Log Recall cache keeps day-clamped facts keyed by mtime/size and reads Local::now

[Bead Pages](../README.md) / bob-cli-ua

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Size:** medium
**Created:** 2026-12-04 03:50:44 EST · **Closed:** 2026-12-12 17:37:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-2q][1] | Same system-timezone vs Bob-timezone class of bug on apollo |
| related | [bead:bob-cli-u8][2] | logs list rides the separate log-history cache that task fixes |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-2q/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u8/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/log_history/scan.rs:99,137; src/native/log_history/parse.rs:244`

`src/native/log_history/scan.rs` (the Log Recall cache behind `bob logs list` and the Gap Note phrase completion) caches one `NoteScan` per note keyed only by `(mtime_ns, size)` under `~/.cache/bob-cli/log-history/catalog-v3-<digest>.json`, but each scan is day-dependent:

1. `scan.rs:99` parses every cache miss with `parse::scan_note(&text, Local::now().date_naive(), ...)`, and `parse.rs:244` (`parse_stamp`) clamps Schedule dates with `.min(today)`. A note scanned yesterday keeps yesterday's clamp today, because its mtime and size did not change.
2. `Local::now()` (scan.rs:99 and :137) ignores Bob's configured timezone and `BOB_NOW`, unlike `bob_env::current_datetime()`, so the clamp and the aggregate `now` disagree with every other Bob surface on hosts whose system zone differs (the apollo Etc/UTC case from bob-cli-2q).
3. The cache ignores `BOB_NO_CACHE` and is not built on the shared vault cache (src/native/vault_cache.rs: build identity, racy-entry rule, admission). It relies on a hand-bumped `CACHE_VERSION`.
4. Per-vault catalogs are never swept: athena has 1,568 files under `~/.cache/bob-cli/log-history`, mostly test temp-dir vaults.

Repro for (1): write a Schedule log entry dated tomorrow in a note, run `bob logs list` today, then run it again after midnight without touching the note: the cached entry keeps the first day's clamp. Setting `BOB_NOW` cannot simulate this, which is bug (2). Found by the bob-cli-s9 landing integration review.

Fix direction: make NoteScan date-free and apply the `today` clamp after load, read the clock through `bob_env::current_datetime()`, honor `BOB_NO_CACHE` (ideally by moving NoteScan into a vault_cache namespace), and sweep stale per-vault catalogs. The persistence write during completion is fixed separately by the bob-cli-s9 landing work.


Log Recall ranking and the Schedule clamp can be a day stale after midnight and disagree with Bob's timezone on hosts whose system zone differs. Bypass-based debugging (`BOB_NO_CACHE=1`) silently still uses this cache, and the cache directory grows without bound on agent hosts.

## Notes

[2026-12-12T22:37:09Z · bob-cli-x9.7] Fixed under bob-cli-x9.7. tests/log_recall_cache.rs: 8 of its 9 cases failed on the old code (legacy Schedule cap used the real day 2026-12-12 instead of BOB_NOW 2026-07-10; configured timezone lost to the system zone; BOB_NO_CACHE=1 created log-history; yesterday's snapshot was reused; human ages used the system clock; old catalogs were never swept) and all 9 pass now. Note facts are date-free in the shared vault_cache namespace log-recall-facts; the cap, scores and ages use bob_env::current_datetime(). On the real vault all five catalogs match the old output apart from scores, which were not compared. just check exit 0.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ua: Log Recall cache keeps day-clamped facts keyed by mtime/size and reads Local::now [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.7][1] | Confirm it is still unowned before closing | 2 |
| read-by | [agent:research.6i.cdx][2] | Record current statuses for the independent top-ten recommendation | 2 |
| read-by | [agent:research.6i.final][3] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.mus][4] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
