# Bead: bob-cli-yp — Native Dataview date typing gaps vs 0.5.68: YYYY-MM dates, IANA-zoned datetimes, duration normalization, null ordering

[Bead Pages](../README.md) / bob-cli-yp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** large
**Created:** 2026-12-15 09:06:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-yn][1] | Same native Dataview temporal typing area (temporal.rs) from bob-cli-y6.4 |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yn/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.4 (PROPOSED FOLLOW-UP note #4), triaged by the bob-cli-y6 land agent. Pre-existing; not caused by bob-cli-y6.

---

\## Bug

- **Location:** `src/native/dataview (value typing, temporal.rs, comparison/sorting)`

Remaining native Dataview date-typing gaps versus 0.5.68, found by the y6.4 (dql-datetime) worker after it typed `YYYY-MM-DDTHH[:MM[:SS]]` values:

1. Bare `YYYY-MM` inline values: Dataview reads a date at the 1st of the month; native keeps text.
2. Bracketed IANA zones (`2026-12-14T19:15:00[America/New_York]`) are not parsed.
3. Inline durations are not normalized: `[e:: 10 days]` is `P10D` natively but `P1W3D` in Dataview.
4. Null ordering: native sorts null last and `null < x` is false; Dataview orders null first.

Each needs a parity fixture in tests/fixtures/dataview_parity cross-checked against Dataview 0.5.68.


bob query results and sort order differ from Obsidian Dataview for these values.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yp: Native Dataview date typing gaps vs 0.5.68: YYYY-MM dates, IANA-zoned datetimes, duration normalization, null ordering [ready]"]
```
