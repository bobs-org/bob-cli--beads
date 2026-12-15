# Bead: bob-cli-92 — Improve small-label readability in wide research Mermaid figures

[Bead Pages](../README.md) / bob-cli-92

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-8y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8y.land.md) · **Size:** large
**Created:** 2026-10-17 22:32:23 EDT

## Description

\## Feature proposal

Triage bob-cli-8y.4 proposals #3 and #6 together: assess landscape pages for diagrams below 0.5 scale and a writing prompt nudge in sase-research-artifacts toward flowchart TD and shorter labels. Use the 12-fence merge_queue_fence_reassessment_explained report from note #1 as the measured fixture (diagrams 3 and 5: 46% and 49%). Pick the smallest useful change; preserve diagram content/direction at render time, vector selectable text, and scale warnings. Locate any prompt source through /sase_repo before editing. No blanket diagram rewriting.

bob-cli-8y A8 intentionally scales down and warns; A10 excludes landscape pages. Prompt authoring is outside bob-cli renderer work. These are improvements to the same measured small-label issue, not acceptance blockers or separate duplicates.

## Notes

[2026-11-17T16:12:43Z · 1dh] 2026-11-17 triage: the writing side may be covered by the mermaid_diagrams skill (flowchart TD, fit scale >= 75%, measurement script; synced into chezmoi 2026-10-24), but nothing wires it into the research-artifacts flow and the renderer-side landscape-page option was never built (ae3a432b only caps tall diagrams).

## References

- [bead:bob-cli-8y.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8y/bob-cli-8y.4.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-92: Improve small-label readability in wide research Mermaid figures [ready]"]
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
