# Bead: bob-cli-7z — Page numbers in the multi-URL collection contents page (two-pass render)

[Bead Pages](../README.md) / bob-cli-7z

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7v.land.md) · **Size:** large
**Created:** 2026-10-15 15:28:08 EDT

## Description

\## Feature proposal

Show page numbers in a multi-URL collection's contents page. `web_clip_render.render_collection` (scripts/web_clip/web_clip_render.py) builds an opening page whose numbered contents entries link to `#part-N`, but Chromium has no `target-counter()`, so v1 prints links without page numbers. A two-pass render would print once, read each `part-N` destination's page index from the PDF, then re-print with the numbers injected into the contents list, keeping the page-1 Highlights marker, the one-bookmark-per-part outline, and continuous footers. The adapter has no pinned PDF parsing dependency today, so the design must choose how to read destinations (for example Chromium's own output via an extra DevTools pass, or a vendored minimal parser). Proposed by the plan of epic bob-cli-7v (out-of-scope list: "contents page numbers (two-pass render)"), recorded by the bob-cli-7v land agent.


Epic bob-cli-7v's plan explicitly ships linked contents without page numbers in v1 and lists the two-pass render as a follow-up; it needs a PDF-reading approach the epic chose not to add.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7z: Page numbers in the multi-URL collection contents page (two-pass render) [ready]"]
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
