# Bead: bob-cli-7j — Per-row successor-offer destination override in Bob Mac Capture and a destination grammar for bob capture --pull-in

[Bead Pages](../README.md) / bob-cli-7j

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-7c.land` · **Size:** large
**Created:** 2026-10-13 17:31:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7c][1] | Successor Offers epic that shipped the offer/pick contract and the Obsidian-only destination override this extends |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7c/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Let a Successor Offer pick choose its Pomodoro destination outside Obsidian, as Obsidian already does with the successor picker's Ctrl+Shift+Enter (docs/task-dependencies.md §12.13, bob-cli-7c.6). In bob capture, extend -p/--pull-in PICKS with a per-pick destination spelling: an existing open entry by name/line, or a new named entry. The value is validated against the staged day text with the same write-free teaching errors as stale picks. In Bob Mac Capture, add a retarget key in the in-panel pull-in choice step (CapturePullInChoice.swift) that lists today's open entries plus 'new…', shows '→ NAME' on the row, and submits the destination through the new grammar. offer.destination is already in the capture JSON, so bob stays the sole write authority (decisions:mac-capture-is-a-thin-client).

The bob-cli-7c epic (plan:202610/successor_offers.md, 'Out of scope (deferred follow-ups)') shipped the override only in Obsidian and explicitly deferred the Mac override and the CLI destination grammar. Proposed by bob-cli-7c.8 note #1; filed by the bob-cli-7c land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7j: Per-row successor-offer destination override in Bob Mac Capture and a destination grammar for bob capture --pull-in [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.37.mus][2] | research ^^ picker per-row destination override and capture pull-in destination grammar | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.37.mus/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
