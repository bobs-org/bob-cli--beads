# Bead: bob-cli-6i — gkeep pull re-pull reports show the journal-recovered reading parent

[Bead Pages](../README.md) / bob-cli-6i

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md) · **Size:** small
**Created:** 2026-10-09 22:40:39 EDT

## Description

\## Feature proposal

Show the recovered parent in `bob gkeep pull` archive-only re-pull reports. bob-cli-5y.10 made the Keep journal's `ref_created` event store the chosen parent, and `Journal::ref_parent` recovers it (both covered by tests), so a re-pull never re-asks. But when a re-pull finds the ref already in the vault and only archives the Keep note, the human and JSON reports say "already in vault" without naming the parent (`→ sase`). Surface it the same way first-pull reports and `gkeep list` (`🔗 ref → sase`) do. Proposed by bob-cli-5y.10--1 note #5.


Outside the bob-cli-5y spec, which required only that the journal store the parent so re-pulls never re-ask. The reports stay accurate without it; this is display polish.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6i: gkeep pull re-pull reports show the journal-recovered reading parent [ready]"]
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
