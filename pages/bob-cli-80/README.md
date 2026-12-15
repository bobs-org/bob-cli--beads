# Bead: bob-cli-80 — Absorb already-captured refs into a new multi-URL collection (--absorb)

[Bead Pages](../README.md) / bob-cli-80

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7v.land.md) · **Size:** large
**Created:** 2026-10-15 15:28:12 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-39][1] | Shares the recapture/versioning design space for already-captured URLs; the bob-cli-7v plan points --absorb at bob-cli-39 |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-39/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a way (the bob-cli-7v plan calls it `--absorb`) for `bob ref create URL URL…` to fold already-captured single-URL references into a new collection instead of refusing. Today any part already in a PDF-backed ref note or queued intake PDF refuses the whole collection (`N of M URLs are already in the library … remove those references first`, src/native/highlights_ref/collection.rs check_collection_overlap), which preserves the one-URL-one-reference invariant. The motivating case: on 2026-10-11 Bryan captured Stripe's two-part "Minions" series as two references a minute apart and linked them by hand; merging them today means deleting both refs (and losing their annotations, reading tasks, and audio) before re-capturing. The design must decide what happens to the absorbed notes, PDFs, annotations, ^ref tasks, dependency edges, and audio, and how `find`, routing, and `duplicate_identity` see the transition. Proposed by the plan of epic bob-cli-7v (out-of-scope list: "--absorb for existing refs"), recorded by the bob-cli-7v land agent.


Epic bob-cli-7v deliberately refuses partial overlap to keep one URL in one reference; absorbing existing refs is a migration with its own design space (shared with bob-cli-39's recapture/versioning question) that the epic's plan defers to v2.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-80: Absorb already-captured refs into a new multi-URL collection (--absorb) [ready]"]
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
