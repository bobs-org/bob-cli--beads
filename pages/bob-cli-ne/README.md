# Bead: bob-cli-ne — Per-PDF unchanged-skip cache inside bob ref scan

[Bead Pages](../README.md) / bob-cli-ne

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nb.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nb.land/README.md) · **Size:** large
**Created:** 2026-11-18 18:55:36 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-mo][1] | Narrowed the writing scan's bob_sync.lock window in the same scan_library/planning path a per-PDF cache would change |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mo/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a per-PDF unchanged-skip cache inside `bob ref scan` so a full writing scan does not re-plan PDFs whose bytes (and relevant ref-note state) are unchanged since their last successful plan. Today every full scan plans every library PDF; on the Mac that costs 78-307 s per run.

`bob tick`'s refs change gate (epic bob-cli-nb, src/native/tick/gates.rs) now skips whole scans when the lib/ and xlib/ listing fingerprint is unchanged, but it still forces a full scan at least every 6 hours and on any single file change, and then re-plans the entire library. A per-PDF cache (keyed by path, size, mtime, and the note-side inputs the planner reads) would make those scans proportional to what changed. The cache must not weaken the bob-cli-9c.1 guarantee that vault-sync never pushes a library PDF without its ref note, and must invalidate on parser or renderer version changes.

Proposed by bob-cli-nb.5 note #4 (PROPOSED FOLLOW-UP), recorded by the bob-cli-nb land agent.


The bob-cli-nb epic owned only the orchestrator and its coarse listing-fingerprint gate; changing how bob ref scan plans individual PDFs is a separate highlights_ref performance change with its own correctness constraints.

## +1 Evidence

> **+1** by `bob-cli-vf.land` · 2026-12-07 08:11:09 EST
> **Observed since:** 2026-12-07 08:05:09 EST
>
> Proposed again by bob-cli-vf.3 note #2 (P3 persistent pdf-marker-facts cache). Source review at f159d8e1 confirms selected PDFs still run through plan_pdfs on every scan; OnceLock parent caching from vf.1 is per invocation, not a persistent unchanged-PDF cache. Retain this existing per-PDF task and reconcile it with bob-cli-u9 for shared hash/index work; no duplicate task created.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ne: Per-PDF unchanged-skip cache inside bob ref scan [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.8a.cld][1] | Prior work on ref scan cost and incremental scan, to cite and avoid duplicating in the Highlights cmd+S research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8a.cld/README.md

<!-- sase:referenced-by:end -->
