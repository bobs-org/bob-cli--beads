# Bead: bob-cli-184 — Review walk landings miss the 0.5 s median: the opening note forces a full freshness rebuild

[Bead Pages](../README.md) / bob-cli-184

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-17p.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.land/README.md) · **Size:** large
**Created:** 2026-12-26 15:28:59 EST

## Description

Proposed by bob-cli-17p.1.5 (note #2) and triaged by the bob-cli-17p.1 land agent. The
epic did not cause it: the rebuild is older, and it became the largest cost left once the
repaints were gone.

`decisions:walk-landings-take-half-a-second` sets the target: from the answer's notice to
the next note on screen, median under 0.5 s and worst under 1 s with five tabs open. On
athena (9,547 notes, 20 landings) the finished build took 0.51 s in the median and 0.73 s
at worst.

A CPU profile of ten landings puts about 143 of 577 busy ms in one full freshness rebuild
(`freshnessEnsureMemo` -> `freshnessMemoDrainToCurrent`). The opening note forces it
through `noteReadyEnsureSnapshot`: about 88 ms from its home card (`homeCardReadyFor` in
`249d`) and about 51 ms from its Ready headings (`noteReadyHeadingEntryForPath` in `190`,
called by `220`).

Idea to test: paint the last counts at once and refresh them after the landing, through a
burst lane so that `api.landingHold` covers it. `decisions:ready-is-freshness-gated`
still holds: the counts may be late, never different.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/190-plugin-note-ready.js (noteReadyEnsureSnapshot), 249d-plugin-home-card-host.js (homeCardReadyFor), 220-plugin-heading-and-review.js
`

On athena, run `npm run profile:obsidian -- --landings 10` as docs/develop/profiler.md describes, twice, and read the median from notice to next note. 2026-12-26: 0.531 s and 0.509 s. On the Mac, `reviewWalk.timings()` shows real landings.


Each review answer that leads to another note waits about 0.14 s longer than it needs to.

## References

- file:explicit:b64de53c9d76c661279916fa

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-184: Review walk landings miss the 0.5 s median: the opening note forces a full freshness rebuild [open]"]
```
