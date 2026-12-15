# Bead: bob-cli-6d — Record the decision that ref tasks live with their parent note

[Bead Pages](../README.md) / bob-cli-6d

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md) · **Size:** small
**Created:** 2026-10-09 22:39:39 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-51][1] | Sibling ref-library decision record; its derived-reading-state claim must agree with the parent-residence record |
| related | [bead:bob-cli-5d][2] | Sibling URL-capture decision record whose @route and fallback claims bob-cli-5y changed |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-51/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5d/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/ref-tasks-live-with-their-parent.md`

Add the accepted decisions record `decisions/ref-tasks-live-with-their-parent.md` ("Ref Tasks Live With Their Parent Note") plus its roster line in `decisions.md`. Epic bob-cli-5y's auto decision memory_ref_parent_decision = no skipped it; every phase (bob-cli-5y.1 through 5y.14) proposed it as a follow-up.

Content the epic plan specified (plan:202610/ref_tasks_live_with_parent.md, closeout step 3):
- Applies to: bob-cli, bob-plugins, Bob Mac Capture, the vault.
- Claim (R1-R8 in short): an open reference has exactly one `#task #ref` reading task in a root area/project/inbox note's `## Tasks`; its residence is the reference's parent (frontmatter `parent` is a projection); `#ref` plus a path-qualified link to the ref note is identity and `^ref-<slug>` is only an address; ref tasks carry no `#hide` and count in lanes, caps, Today, and pickers; the one review exception is that due Ready refs walk REFERENCES on `reference_interval` (never NEW, never decide) while Next/Pending refs walk their lanes daily; bob-cli is the only authority for grammar and parent resolution.
- Why: the rejected alternatives in the research report (`research:202610/ref_tasks_move_into_parent_notes/ref_tasks_move_into_parent_notes.md`): in-note `^ref` trackers with `#hide` (invisible to lanes, caps, Today, pickers; `^ref` collisions; drifting hand-written wrappers), a `## References` section or other non-archiving home (J6 out of scope).
- Cost: lane and cap pressure (Next 18/15, Pending 18/10 right after migration), a vault-wide locator walk per command (+40-80 ms measured by bob-cli-5y.5), Mac `bob` install coupling for scans.
- Reopens when: `orphan_ref_task` appears in practice, or the daily lane review of refs is rubber-stamped.
- Evidence: the research report, the plan, and commits e0ba61b, e04c421, 9041927, 4016229, 7e838c8, e6aa7a4, 8905153, 091eda9, f315c58 (bob-cli); 947615d, a0a417a (bob-plugins); aa47c1f, f51cdc1 (bob-mac-capture).
- Link [[task-lanes-are-sticky]], [[review-walk-is-tiered]], [[note-ready-cap-counts-the-lane]], [[mac-capture-is-a-thin-client]].

Coordinate with bob-cli-51 and bob-cli-5d (sibling ref-library decision records whose claims this epic changed; both carry context notes). Closing requires Bryan's permission plus `sase memory init`.

## Notes

[2026-11-17T16:10:41Z · 1dh] 2026-11-17 triage (re-scope): the draft's REFERENCES tier / reference_interval claim is now false (decisions:recurring-occurrences-walk-when-due says schema 13 retired the REFERENCES tier). Parent residence is already in glossary:reference-task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6d: Record the decision that ref tasks live with their parent note [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:65--2][1] | Need to compare this open memory task with the skipped freshness-policy updates | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.65.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
