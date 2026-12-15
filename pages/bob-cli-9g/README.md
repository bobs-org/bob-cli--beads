# Bead: bob-cli-9g — Split the REFERENCES badge tooltip into awake and snoozed counts

[Bead Pages](../README.md) / bob-cli-9g

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-99.land` · **Size:** medium
**Created:** 2026-10-18 16:03:07 EDT

## Description

\## Feature proposal

Show awake versus snoozed reference counts in the dash REFERENCES badge tooltip using bob ref list JSON or the shared Reading Board data seam. Keep the displayed Base-view count contract unless the owner explicitly approves changing it. Existing docs/dashboard.md and dashboardCollections still count refs.base Reading Queue, while readingBoardModel already computes awake/snoozed. Proposed by bob-cli-99.4 note 2; reuse the authoritative read-only data path and add focused tooltip/cache tests.

plan:202610/reading_board.md explicitly preserves REFERENCES badge semantics and refs.base; changing the tooltip is a separately proposed product enhancement.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9g: Split the REFERENCES badge tooltip into awake and snoozed counts [ready]"]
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
