# Bead: bob-cli-7y — Replay saved pages (-H) for multi-URL bob ref create collections

[Bead Pages](../README.md) / bob-cli-7y

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7v.land.md) · **Size:** large
**Created:** 2026-10-15 15:28:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7v.7][1] | bob-cli-7v.7's live Squarespace collection verification timed out in the browser with no -H replay fallback |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7v/bob-cli-7v.7.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Let `bob ref create URL URL… ` replay saved pages for a multi-URL collection, so a reading packet from a site that blocks or times out headless/headed browser navigation can still become one reference. Today `-H/--html` with two or more URLs exits 2 (`--html replays one saved page; several URLs are captured live`, src/native/highlights_ref/collection.rs validate_targets). The design needs a pairing grammar (for example a repeatable `-H FILE` matched to URLs by position, or `URL=FILE` targets), must keep the fail-fast/no-network gate for naming, and must feed each saved page into the existing per-part `render:false` capture before `compose`. Evidence: bob-cli-7v.7's live verification of a two-part Squarespace collection timed out in the browser on both runs (dry run on part 2, real run on part 1 after 45 s) while plain curl fetched both URLs, and collection `--html` replay was unavailable as a workaround. Proposed by the plan of epic bob-cli-7v (out-of-scope list: "-H with several URLs"), recorded by the bob-cli-7v land agent.


Epic bob-cli-7v deliberately scoped v1 collections to live captures; its plan lists `-H` with several URLs as an explicit out-of-scope follow-up, and the pairing grammar is a CLI design decision the epic never made.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7y: Replay saved pages (-H) for multi-URL bob ref create collections [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
