# Bead: bob-cli-7t — Record the existing-task owner rule for capture & and \* as a decisions strand

[Bead Pages](../README.md) / bob-cli-7t

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7r.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7r.land.md) · **Size:** small
**Created:** 2026-10-14 20:44:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7r][1] | Source epic whose phases proposed this decisions strand (decision_record=no auto-decision) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7r/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/existing-task-owners-relate.md`

Proposed by bob-cli-7r phases .1, .2, .3, .5, .6 and .7 (PROPOSED FOLLOW-UP notes); deferred because epic bob-cli-7r's auto decision (no human review) was `decision_record = no`. Needs Bryan's explicit approval before any memory edit.

Add a new strand to the `decisions` web, e.g. `sase/memory/decisions/existing-task-owners-relate.md`, recording:

- **Claim.** `&` and `*` hang on the item's task: task text means a new task; an existing-task marker with no text means that task. Spellings: `@route+id` (canonical, leading or trailing), `@@route+id` (inherited), and the bare aliases `@route:id` and `^route:id`, which name the owner and never link it. A bare-owner (relationship-only) item refuses text-bearing extras (`p:`, `s:`, `%…`, child bullets) with the single shared `relationship_needs_text` message in both parse and execute. A Done or Canceled task can never block (`*` owner refused). `+`/`+query` beside `&`/`*` is the incomplete owner selector, never a task.
- **Why.** The §1 defects in plan:202610/capture_relate_existing_tasks.md (empty bullet on inherited owners, reopened closed `*` owners, junk `+`/`^route:id` inbox tasks, parse/execute disagreement). Rejected alternatives: linking through `@route:id *T`; applying `p:`/`s:` to the existing owner; a separate owner sigil.
- **Cost.** The non-linking aliases differ from the new-task `N @route:id *T` linking idiom; keeping a session alive needs the documented two-item idiom.
- **Reopens when.** Bryan wants alias linking or owners in unroutable notes.

Cite bob-cli commits 2f67276, 785d4ea, 2b884f5, 5a31133, 75a1809 and bob-mac-capture e41dee2, e5b2ef3 (plus the bob-cli-7r land tale's commits). Link `[[decisions:capture-star-blocks-existing-tasks]]` and `[[decisions:mac-capture-is-a-thin-client]]`. Run `sase memory init`.

## Notes

[2026-11-17T16:10:58Z · 1dh] 2026-11-17 triage (re-scope): capture spellings changed after this was filed (caret marker, . and ; aliases); re-derive the owner rule from current docs/capture.md before recording.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7t: Record the existing-task owner rule for capture & and * as a decisions strand [ready]"]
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
