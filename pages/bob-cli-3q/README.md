# Bead: bob-cli-3q — Task-line ⛓ open/total dependency mini-badge

[Bead Pages](../README.md) / bob-cli-3q

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3n.land.md) · **Size:** medium
**Created:** 2026-10-02 23:16:09 EDT

## Description

\## Feature proposal

Add a compact task-line mini-badge (e.g. `⛓ 1/2` = open/total prerequisites) to the dependent task's own line, so a collapsed or scrolled task shows its dependency state without the Depends-On line being visible. It would reuse bob-ledger-tools' dependency chip model (`dependencyChipModel`, the Tasks-memo lookup) shipped by epic bob-cli-3n and follow the same fixed-height inline-widget rules as the freshness mark (`.bob-fresh-mark`), with a toggle like "Toggle dependency chips".

Proposed by bob-cli-3n.11 (publish phase, PROPOSED FOLLOW-UP note #3); the epic plan lists the task-line mini-badge under "Deliberately not doing" (deferred display).


Epic bob-cli-3n's approved plan explicitly deferred the task-line mini-badge as a display enhancement; the epic's chips render only on the Depends-On line itself. It is new UI, not a gap in the shipped contract.

## Notes

[2026-10-13T19:35:10Z · bob-cli-7e.land] From bob-cli-7e.9 (BLOCKS lines rollout) PROPOSED FOLLOW-UP: the task-line ⛓ mini-badge should reuse the bob-ledger-tools BLOCKS reverse index (141-blocks-model blocksDependentsIndex, built once per Tasks-memo generation) instead of building another dependents index. Contract: docs/task-dependencies.md §14.9.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3q: Task-line ⛓ open/total dependency mini-badge [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-7e.land][1] | Triage bob-cli-7e follow-ups against related beads | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7e.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
