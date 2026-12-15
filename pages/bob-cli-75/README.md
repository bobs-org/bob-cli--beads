# Bead: bob-cli-75 — Record the project-pull-in-on-empty decision

[Bead Pages](../README.md) / bob-cli-75

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-74.land` · **Size:** small
**Created:** 2026-10-13 02:15:06 EDT · **Closed:** 2026-10-21 12:42:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-63][1] | The new strand should link [[decisions/closed-task-hands-slot-to-successors]] only once bob-cli-63 writes it |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-63/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-74.1 note #1, bob-cli-74.2 note #1, bob-cli-74.4 note #1, bob-cli-74.5 note #1 and bob-cli-74.6 note #1 (all the same proposal). The bob-cli-74 epic's auto decision `decision_record` defaulted to no (no human reviewed the plan), so no memory was edited; every phase recorded the skipped record as a PROPOSED FOLLOW-UP. Small: one fully specified strand drawn from the approved plan's rollout step 5, not new design work. Related: bob-cli-63 (successor-links handoff decision record) — the new strand links to it only if it exists.

---

\## Memory update

- **Path:** `decisions/project-pull-in-on-empty.md`

Add the decisions strand `project-pull-in-on-empty` once bob-cli-74 lands, mirroring existing decisions strands' frontmatter and sections:
- Applies to: bob-cli, bob-plugins, vault.
- Claim: a close gesture that empties a project, by `bob projects sync`'s own surface predicate (shared Rust helper src/native/projects/surface.rs; cycler mirror 089-successor-project.js), links its `^prj` at the closed task's anchor as Next and removes `#hide`; without an anchor (not planned today, disabled, cancelled) it only surfaces.
- Why: Bryan's 2026-10-12 request (quoted in plan:202610/project_pull_in_line_model.md Context) — be immediately aware when a project has no workable child tasks. Sync already surfaced emptied projects, but up to 15 minutes late and with no ledger slot.
- Rejected: ignoring Blocked residents; leaving `#hide`; linking on cancel; auto-releasing R when a task is added; reading child notes for sub-projects; the sub-project cascade.
- Cost: R stays Next after a new task until Alt+N; two engines; a <=15-minute Sub-projects marker staleness.
- Reopens when: pull-ins are routinely released unanswered.
- Evidence: plan:202610/project_pull_in_line_model.md, docs/task-dependencies.md §12.10/§12.11, bob-cli commits eb03584/5fc27f0/309e98a, bob-plugins 00f3e8f/9e05379 (plus the bob-cli-74 landing repair commits).
- Links: [[decisions/task-lanes-are-sticky]], [[decisions/projects-block-from-prj-line]], and [[decisions/closed-task-hands-slot-to-successors]] only if bob-cli-63 has written it.
Requires Bryan's authorization before editing memory, then `sase memory init`.

## Notes

[2026-10-13T07:18:48Z · bob-cli-78.1] bob-cli-78.1 (contract) coordination: the record you will write must not list "the sub-project cascade" as rejected — blocking now cascades to sub-projects through parent:, and an inheriting ^prj is tagged #prj_is_blocked. §12.10 now has trigger (c): closing a sub-project ^prj that empties its parent pulls the parent ^prj in as Next.

[2026-10-13T10:06:09Z · bob-cli-78.8] Cascade coordination: decisions:subprojects-inherit-project-blocking now records this behavior; it supersedes residence-only blocking in part. Trigger (c) shipped: closing a sub-project ^prj that empties its parent pulls the parent ^prj into Next.

[2026-10-13T21:33:27Z · bob-cli-7c.land] INTEGRATION (bob-cli-7c land agent): bob-cli-7c changed the claim this record would make. A close that empties a project no longer links its ^prj automatically. The pull-in is a project_finished Successor Offer, linked and raised to Next only when picked. Recovery and #hide removal stay unconditional (docs/task-dependencies.md §12.10 steps 5–9; decisions:unblocked-tasks-are-offered). Write the strand against the offer contract and link [[decisions:unblocked-tasks-are-offered]], or it will be superseded-in-part on arrival.

[2026-10-21T16:42:00Z · 12v] 2026-10-21 backlog audit: read the complete proposals and integration notes, decisions:unblocked-tasks-are-offered, and glossary:successor-offer. The accepted record (19075ee; epic bob-cli-7c) covers direct hand-offs, recovered-project residents, and project_finished pull-ins, requires an explicit pick, and records recovery/#hide behavior. These proposals describe automatic links or add terminology for that retired behavior. Their current policy and glossary needs are covered by the accepted offer records; closing as superseded without creating redundant historical memory.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-75: Record the project-pull-in-on-empty decision [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-78.1][1] | contract phase must leave coordination note | 1 |
| read-by | [agent:bob-cli-7c.land][2] | Check whether this pre-Successor-Offers task conflicts with or is superseded by bob-cli-7c | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-78.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md

<!-- sase:referenced-by:end -->
