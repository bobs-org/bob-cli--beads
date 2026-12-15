# Bead: bob-cli-3y — Review-walk decision record predates the tracker tiers

[Bead Pages](../README.md) / bob-cli-3y

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0vp](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0vp.md) · **Size:** small
**Created:** 2026-10-03 14:52:45 EDT · **Closed:** 2026-10-27 14:41:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5q][1] | Both need to supersede review-walk-is-tiered; 3y owns tracker scope and cadence, while 5q owns the separate deferred RECURRING contract |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5q/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/review-walk-is-tiered.md` (strand of the `decisions` web)

Propose a new decision record that partly supersedes `review-walk-is-tiered` for the tracker tiers, leaving the existing record immutable: (1) PROJECTS is gated by `bob projects sync`'s `#hide` alone — no open-task occupancy count, no frontmatter `scheduled` gate, no `project_scheduled_invalid` lint; (2) REFERENCES walks between RETURNED and ROTTEN for every due in-scope `^ref` (never-confirmed Ready references included, on `reference_interval` when set else the Ready chain, in any lane, even with `pending_interval`/`next_interval: false`); (3) the walk order is NEW → PROJECTS → PENDING → NEXT → RETURNED → REFERENCES → ROTTEN with both tracker tiers on the commitment side of the ROTTEN boundary. Source: implemented from `plan:202610/tracker_hide_gate_and_references_tier.md` (bob-cli schema 7, ledger-tools 1.26.0, nav-hotkeys 1.71.0, `reference_interval: 7`). The record already predated the PROJECTS tier, so the new record should cover both tracker tiers together. Mark the old record with `metadata.status` plus `superseded_by` and a `[[...]]` back-link per the web's immutability rule.

---

\## Memory update

- **Path:** `decisions/review-walk-is-tiered.md`

\## Memory update

- **Path:** `decisions/review-walk-is-tiered.md` (strand of the `decisions` web)

Propose a new decision record that partly supersedes `review-walk-is-tiered` for the tracker tiers, leaving the existing record immutable: (1) PROJECTS is gated by `bob projects sync`'s `#hide` alone — no open-task occupancy count, no frontmatter `scheduled` gate, no `project_scheduled_invalid` lint; (2) REFERENCES walks between RETURNED and ROTTEN for every due in-scope `^ref` (never-confirmed Ready references included, on `reference_interval` when set else the Ready chain, in any lane, even with `pending_interval`/`next_interval: false`); (3) the walk order is NEW → PROJECTS → PENDING → NEXT → RETURNED → REFERENCES → ROTTEN with both tracker tiers on the commitment side of the ROTTEN boundary. Source: implemented from `plan:202610/tracker_hide_gate_and_references_tier.md` (bob-cli schema 7, ledger-tools 1.26.0, nav-hotkeys 1.71.0, `reference_interval: 7`). The record already predated the PROJECTS tier, so the new record should cover both tracker tiers together. Mark the old record with `metadata.status` plus `superseded_by` and a `[[...]]` back-link per the web's immutability rule.

## Notes

[2026-10-04T15:43:22Z · bob-cli-48.land] Overlap from bob-cli-48 (landed 2026-10-04): at Bryan's request, bob-cli-48 amended decisions/review-walk-is-tiered inline for PRE/POST checklist tiers. Bryan allowed inline edits for that change only. Its Claim now states the nine-tier order PRE → NEW → PROJECTS → PENDING → NEXT → RETURNED → REFERENCES → ROTTEN → POST, so item (3) here (walk order with both tracker tiers on the commitment side) is now in the record. Items (1) and (2) are still unrecorded: the PROJECTS gate on bob projects sync's #hide alone, and the REFERENCES scope and cadence (reference_interval, any lane, never-confirmed refs). Its Evidence still cites api.freshness v4 and nav 1.50.0. Re-read the amended record before writing the successor record.

[2026-10-20T21:40:09Z · bob-cli-a0.land] Supplementary context from bob-cli-a0.land (bob-cli-a0.8 note #1): docs/freshness.md schema history (line 497) says schemas 7-12 had a REFERENCES tier and schema 13 removed it, so references now walk through ordinary NEW/lane/TICKLER/ROTTEN groups. The REFERENCES-tier record this task proposes would describe a retired shape. Recheck the current contract before writing it, and coordinate with bob-cli-5q, which now carries evidence that the public glossary still shows REFERENCES.

[2026-10-27T18:41:59Z · 14v] Verified 2026-10-27 against docs/freshness.md (schema 14 tier list, schema history line ~513, PROJECTS #hide gate line ~503) and sase memory read decisions:review-walk-is-tiered / glossary:task-freshness. Live remainder recorded as a CONSOLIDATED note on bob-cli-5q.

## +1 Evidence

> **+1** by `65` · 2026-10-10 06:23:09 EDT
> **Observed since:** 2026-10-10 06:21:17 EDT
>
> Approved plan: plan:202610/unify_reference_task_freshness.md (artifact file:explicit:021c6821d3325cddb7ab2511) replaces the separate reference tracker and reference_interval details with ordinary Ready/Pending/Next freshness, and removes REFERENCES from the current review order. The plan's auto decisions decline both the new reference policy decision and the review-walk supersession; preserve those edits for separate authorization and reconcile this task's proposed successor record with the landed contract. The existing PROJECTS gate portion of this task remains separate.
>
> **References:** file:explicit:021c6821d3325cddb7ab2511

## References

- file:explicit:021c6821d3325cddb7ab2511

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3y: Review-walk decision record predates the tracker tiers [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:65--2][1] | Need to compare this open memory task with the skipped freshness-policy updates | 1 |
| read-by | [agent:bob-cli-48.land][2] | Check whether bob-cli-48's inline amendment of review-walk-is-tiered resolved this | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.0u.final][4] | Check whether review-walk decision staleness is already reported | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.65.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-48.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0u.final/README.md

<!-- sase:referenced-by:end -->
