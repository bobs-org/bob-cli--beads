# Bead: bob-cli-kn — Task-wikilink cold index runs an unchunked ~20-28 ms basename rebuild after its last yield

[Bead Pages](../README.md) / bob-cli-kn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kj.land.md) · **Size:** medium
**Created:** 2026-11-11 19:20:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f8][1] | Sibling cold-build observation recorded on f8; kj.6 showed the tail is independent of the f8 snapshot/rank cause |
| related | [bead:bob-cli-uh][2] | Both touch basename membership; uh covers repeated live edits, kn the single cold-build endBatch tail |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f8/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uh/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-kj.6 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-kj
land agent. kj.6 measured it while fixing bob-cli-f8 and found it independent of the
decorateRow/hidden-class cause it repaired. It is not caused by bob-cli-kj.

\## What is wrong

`TaskWikilinkIndex.warmUpFromVault` (bob-plugins
`plugins/block-id-prompt/src/036-task-wikilink-index.js`, ~lines 440-515) ingests notes
in scheduled chunks and yields once a chunk passes `yieldAfterMs`, under the 16 ms
cold-build chunk contract. After the last yield, though, the `finally { this.endBatch() }`
runs `rebuildBasename()` (`buildBasenameIndex([...this.entries.keys()])`, ~line 115)
synchronously over every entry, together with any files ingested since that yield.

kj.6's developer diagnostic (`scripts/task-wikilink-index-perf-diag.cjs`, which now
reports `tailCpuMs`) measured this un-yielded tail at **15.7-27.8 ms of CPU** on the
6,500-note / 5,000-task synthetic vault. Scheduled chunks stayed under 16 ms. The
performance test (`scripts/test-block-id-prompt-task-wikilink-index-performance.cjs`)
samples only scheduled chunks (`chunkCpuMs`), so the tail never counts against the
16 ms budget.

\## Impact

On a cold `((` picker index build, Obsidian's main thread runs one ~20-28 ms block
right at the end of warm-up. That can drop a frame or two during typing just after a
vault opens. It is a one-time jank, not a steady-state cost.

\## Fix direction

Keep the 16 ms scheduled-chunk contract. Either chunk the final basename rebuild (or
build it incrementally while ingesting, so `endBatch` only finalizes), or yield before
`endBatch` and rebuild in bounded slices. Then make the performance test charge the
tail against the chunk budget so it cannot regress silently. Do not raise the 16 ms
budget.

---

\## Bug

- **Location:** `bob-plugins plugins/block-id-prompt/src/036-task-wikilink-index.js: TaskWikilinkIndex.warmUpFromVault -> finally endBatch -> rebuildBasename`

node scripts/task-wikilink-index-perf-diag.cjs in bob-plugins and read coldBuild tailCpuMs (kj.6 measured 15.7-27.8 ms; scheduled chunks stay under 16 ms).

One ~20-28 ms main-thread block at the end of each cold ((-picker index build on a 6,500-note vault, outside the 16 ms chunk budget the test enforces.

## +1 Evidence

> **+1** by `bob-cli-pq.land` · 2026-11-23 14:57:55 EST
> **Observed since:** 2026-11-23 14:42:15 EST
>
> bob-cli-pq.3 (note #6, PROPOSED FOLLOW-UP via bob-cli-pq.land): full bob-plugins npm test on b75ed489+pq.3 hit the task-wikilink cold-build chunk assertion at 17.7ms >16ms; passed serially on the unchanged implementation. pq.3 changed no task-wikilink code.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kn: Task-wikilink cold index runs an unchunked ~20-28 ms basename rebuild after its last yield [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cv--1][1] | Classify final full-suite timing failures against exact known nodes and retired umbrellas | 1 |
| read-by | [agent:bob-cli-pq.land][2] | Check whether pq.3 timing flake proposal duplicates this task | 1 |
| read-by | [agent:bob-cli-qi.land--g][3] | Compare the observed task-wikilink cold-index chunk threshold failure with its existing tracker | 1 |
| read-by | [agent:fn][4] | Determine whether independently observed viewport and cold-index timing failures already have exact-node trackers | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pq.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.fn/README.md

<!-- sase:referenced-by:end -->
