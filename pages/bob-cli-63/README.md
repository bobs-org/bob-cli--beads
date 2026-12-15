# Bead: bob-cli-63 — Record the accepted successor-links handoff decision

[Bead Pages](../README.md) / bob-cli-63

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-5w.land` · **Size:** small
**Created:** 2026-10-09 15:49:57 EDT · **Closed:** 2026-10-21 12:42:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-75][1] | The new strand should link [[decisions/closed-task-hands-slot-to-successors]] only once bob-cli-63 writes it |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-75/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-5w.1 notes 2-3, .2 notes 2-3, .3 notes 1-2, .4 notes 1-2, .5 notes 1-2, .6 notes 1-2, .7 note 2, .8 notes 1-2, .9 notes 1-2, .10 notes 1-2, and .11 notes 1-2. This bead is the decision-record half; glossary change is separate. No memory was changed in the epic. Small: one fully specified strand based on the accepted plan, not new design work.

---

\## Memory update

- **Path:** `decisions/closed-task-hands-slot-to-successors.md`

After the successor-links epic lands, record the accepted planned-close handoff rule across bob-cli, bob-plugins, and Bob Mac Capture. Cite plan:202610/successor_links.md and docs/task-dependencies.md section 12; capture trigger, eligibility, placement, writes, notice, kill switch, rejected alternatives, sticky-Next/minted-ID/continuation costs, and the plan reopening criterion. Follow the decisions web conventions; require authorization before editing memory.

## Notes

[2026-10-13T21:33:17Z · bob-cli-7c.land] INTEGRATION (bob-cli-7c land agent): bob-cli-7c (Successor Offers) has replaced the auto-link handoff this record would describe. decisions:unblocked-tasks-are-offered (bob-cli-7c.8, 19075ee) is now the accepted rule: every would-be successor link is an explicit offer, and nothing links unless picked. Do not record closed-task-hands-slot-to-successors as current policy. If Bryan still wants a historical record, it must carry metadata.status: superseded with superseded_by decisions:unblocked-tasks-are-offered. Otherwise cancel this task as superseded.

[2026-10-21T16:42:00Z · 12v] 2026-10-21 backlog audit: read the complete proposals and integration notes, decisions:unblocked-tasks-are-offered, and glossary:successor-offer. The accepted record (19075ee; epic bob-cli-7c) covers direct hand-offs, recovered-project residents, and project_finished pull-ins, requires an explicit pick, and records recovery/#hide behavior. These proposals describe automatic links or add terminology for that retired behavior. Their current policy and glossary needs are covered by the accepted offer records; closing as superseded without creating redundant historical memory.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-63: Record the accepted successor-links handoff decision [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-7c.land][1] | Check whether this pre-Successor-Offers task conflicts with or is superseded by bob-cli-7c | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md

<!-- sase:referenced-by:end -->
