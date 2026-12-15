# Bead: bob-cli-5d — Record the decision that a bare public link is reading intent routed through ref jobs

[Bead Pages](../README.md) / bob-cli-5d

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-52.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-52.land.md) · **Size:** small
**Created:** 2026-10-07 12:15:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6d][1] | Sibling URL-capture decision record whose @route and fallback claims bob-cli-5y changed |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6d/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions.md`

Add an accepted decisions record (new strand under decisions/, plus its roster line in decisions.md) for epic bob-cli-52 (plan:202610/url_capture_ref_routing.md, design decisions 1-4 and 12):

- Claim: a bare public link is reading intent. A capture item whose whole text is one eligible public http(s) URL becomes a reading-queue reference through a durable background ref job (`bob ref jobs`). A failed clip falls back to exactly the inbox task capture would have written, plus a ⚠️ child with the reason and a `bob ref create` retry command. Capture never blocks on the network. `bob gkeep pull` clips URL-only Keep notes inline, before the vault lock, and archives a note only after a terminal outcome. Anything more than a bare link (prose, @route, #tag, operators, forced flags, @@) stays a task. Corporate short links, IP literals, and exclude_hosts stay tasks. -R/--no-ref and the highlights.url_routing toggles opt out.
- Rejected alternatives: inline synchronous clipping (the Mac's 20 s timeout and lane cancellation would kill it, and offline capture would fail); a longer app timeout (it moves orchestration into Swift); a vault sweeper (a second writer with unbounded latency).
- Evidence: commits 2eafe60, 3232214, df9d504, 98fd8ae, f4fb812, 0a8c879 and c9b361b; the research report research:202610/url_capture_ref_intake_routing; and Bryan's approval of the plan.
- It complements `mac-capture-is-a-thin-client`: the Mac app only presents the `ref` object.

## Notes

[2026-10-10T02:39:05Z · bob-cli-5y.land] Context from bob-cli-5y.land: epic bob-cli-5y (plan:202610/ref_tasks_live_with_parent.md, J11 + design call 5; commits e6aa7a4, 091eda9) changed two claims in this proposed record. (1) A bare URL plus exactly one @route token, a bare URL under @route, or a bare URL with -r ROUTE now becomes a ref filed under that route (aliases allowed; an unresolvable route is an error with resolver hints) instead of staying a task. (2) A failed clip's fallback task now lands in the ref's parent note, and the retry command carries -P <parent>. Write the record against the current contract (docs/capture.md, docs/ref-jobs.md).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5d: Record the decision that a bare public link is reading intent routed through ref jobs [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][4] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
