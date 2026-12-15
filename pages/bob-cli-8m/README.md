# Bead: bob-cli-8m — Record that annotation-task intake follows every open reference status

[Bead Pages](../README.md) / bob-cli-8m

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.8d` · **Size:** small
**Created:** 2026-10-16 18:48:45 EDT

## Description

Plan plan:202610/annotation_task_intake_open_refs.md asked for an accepted decisions strand `decisions:annotation-tasks-import-from-open-refs`. Auto-decision `decision_record = no` skipped it, so this implementation must not edit decisions memory. File the skipped record here so a later worker can add the strand with `/sase_memory_write` and `sase memory init`.

\## Memory update

- **Path:** `decisions/annotation-tasks-import-from-open-refs.md`

Add an accepted decisions strand `decisions:annotation-tasks-import-from-open-refs` (use `/sase_memory_write`). Applies to: bob-cli. Claim: annotation `#task` bullets import while the reference is open (`ready`, `next`, or `wip`) or on the run that closes or reopens it; terminal references (`read`, `abandoned`, `legacy`) never import. Why: `[h::]` dedup and the vault-wide `processed_task_index` supersede the June `wip` gate, and `wip` became the sticky PENDING lane rather than "started reading". Evidence: commit `7a5bee39`, prompt `highlight_task_routing_processed_index`, `decisions:task-lanes-are-sticky`, plan:202610/annotation_task_intake_open_refs.md, and this change's commit. Then run `sase memory init`.

---

\## Memory update

- **Path:** `decisions/annotation-tasks-import-from-open-refs.md`

Add accepted strand decisions:annotation-tasks-import-from-open-refs: annotation #task bullets import while the reference is open (ready, next, or wip) or on the run that closes or reopens it; terminal references (read, abandoned, legacy) never import. Why: [h::] dedup supersedes the June wip gate, and wip became the sticky PENDING lane. Evidence: commit 7a5bee39, prompt highlight_task_routing_processed_index, decisions:task-lanes-are-sticky, plan:202610/annotation_task_intake_open_refs.md, and this change's commit. Then run sase memory init.

## References

- [plan:202610/annotation\_task\_intake\_open\_refs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/annotation_task_intake_open_refs.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8m: Record that annotation-task intake follows every open reference status [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
