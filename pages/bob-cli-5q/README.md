# Bead: bob-cli-5q — Record the due-occurrence RECURRING walk contract in decision and freshness memory

[Bead Pages](../README.md) / bob-cli-5q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5p.land.md) · **Size:** small
**Created:** 2026-10-08 12:16:17 EDT · **Closed:** 2026-10-27 15:09:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3y][1] | Both need to supersede review-walk-is-tiered; 3y owns tracker scope and cadence, while 5q owns the separate deferred RECURRING contract |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3y/README.md

<!-- sase:links:end -->

## Description

Proposed independently by bob-cli-5p.1 note #1, bob-cli-5p.2 note #2, bob-cli-5p.3 note #1, and bob-cli-5p.4 note #1. The approved epic DECISIONS explicitly select memory_records=no, prohibit memory edits, and require a memory task for the deferred changes. Audited reads on 2026-10-08 confirm decisions/review-walk-is-tiered.md still says recurring tasks are in no tier except PRE/POST; glossary/task-freshness.md still lists nine tiers. Rust schema 11 and ledger namespace v9 now add due-occurrence RECURRING between NEXT and TICKLER.

After explicit memory authorization, add decisions/recurring-occurrences-walk-when-due.md with the shared contract, selected tier_position=before_tickler and ctrl_alt_f=refuse, alternatives, costs, reopening criteria, and evidence from plan:202610/recurring_review_tier.md, Rust 56a5e68, ledger 9233b0c, and the eventual nav landing. Mark the older decisions/review-walk-is-tiered.md superseded-in-part with superseded_by and a back-link identifying the retired order, blanket recurring exclusion, and broad rejected alternative; preserve the immutable accepted body. Update glossary/task-freshness.md to ten tiers and explain that recurring occurrences are never stamped and resolve through completion, rescheduling past today, Today linkage, or cancellation through Tasks. Run sase memory init after approved edits. Do not infer permission from this task's ready state.

This is distinct from bob-cli-3y, which covers unrecorded PROJECTS hide gating and REFERENCES cadence/scope, not RECURRING; coordinate supersession of the shared older record with that worker. Size small: exact paths and intended wording are already specified in the approved epic's memory_records branch.

---

\## Memory update

- **Path:** `decisions/review-walk-is-tiered.md`

Proposed independently by bob-cli-5p.1 note #1, bob-cli-5p.2 note #2, bob-cli-5p.3 note #1, and bob-cli-5p.4 note #1. The approved epic DECISIONS explicitly select memory_records=no, prohibit memory edits, and require a memory task for the deferred changes. Audited reads on 2026-10-08 confirm decisions/review-walk-is-tiered.md still says recurring tasks are in no tier except PRE/POST; glossary/task-freshness.md still lists nine tiers. Rust schema 11 and ledger namespace v9 now add due-occurrence RECURRING between NEXT and TICKLER.

After explicit memory authorization, add decisions/recurring-occurrences-walk-when-due.md with the shared contract, selected tier_position=before_tickler and ctrl_alt_f=refuse, alternatives, costs, reopening criteria, and evidence from plan:202610/recurring_review_tier.md, Rust 56a5e68, ledger 9233b0c, and the eventual nav landing. Mark the older decisions/review-walk-is-tiered.md superseded-in-part with superseded_by and a back-link identifying the retired order, blanket recurring exclusion, and broad rejected alternative; preserve the immutable accepted body. Update glossary/task-freshness.md to ten tiers and explain that recurring occurrences are never stamped and resolve through completion, rescheduling past today, Today linkage, or cancellation through Tasks. Run sase memory init after approved edits. Do not infer permission from this task's ready state.

This is distinct from bob-cli-3y, which covers unrecorded PROJECTS hide gating and REFERENCES cadence/scope, not RECURRING; coordinate supersession of the shared older record with that worker. Size small: exact paths and intended wording are already specified in the approved epic's memory_records branch.

## Notes

[2026-10-27T18:41:56Z · 14v] CONSOLIDATED from bob-cli-3y (closed superseded, 2026-10-27 triage). Current contract (docs/freshness.md schema 14, lines ~430/511/513): the walk is PRE → NEW → PROJECTS → PENDING → NEXT → RECURRING → TICKLER → ROTTEN → POST. Schema 13 retired the REFERENCES tier; refs now walk through ordinary NEW/lane/TICKLER/ROTTEN groups. The inlined decisions roster line and decisions/review-walk-is-tiered still say '... NEXT → TICKLER → REFERENCES → ROTTEN → POST', and glossary:task-freshness repeats that order. So the one superseding record this task writes should cover: (1) RECURRING (this task's original scope); (2) removal of the REFERENCES tier (refs are ordinary tasks; ^prj stays the only tracker exception); (3) 3y's still-unrecorded PROJECTS gate: a ^prj walks only when it lacks #hide, which bob projects sync owns (docs/freshness.md line ~503), with no open-task occupancy count and no frontmatter scheduled gate. Update glossary:task-freshness to the same nine-tier order. Memory edits still need Bryan's authorization.

[2026-10-27T19:09:58Z · bob-cli-d7.4] Added decisions/recurring-occurrences-walk-when-due (tier_position=before_tickler, ctrl_alt_f=refuse, schema 13 retired REFERENCES, PROJECTS walks only without #hide). Marked decisions/review-walk-is-tiered superseded-in-part with a back-link. Updated glossary:task-freshness to PRE → NEW → PROJECTS → PENDING → NEXT → RECURRING → TICKLER → ROTTEN → POST. sase memory init, just docs-gen, just docs-check passed (generated docs/develop/decisions.md and docs/reference/glossary.md).

## +1 Evidence

> **+1** by `65` · 2026-10-10 06:23:18 EDT
> **Observed since:** 2026-10-10 06:21:17 EDT
>
> Approved plan: plan:202610/unify_reference_task_freshness.md (artifact file:explicit:021c6821d3325cddb7ab2511) also declines updating glossary/task-freshness.md, but lands a new current tier order with no REFERENCES tier and ordinary reference-task freshness. Coordinate this glossary edit with the recurring contract already tracked here; use the implemented order and keep the recurring-specific requirements that remain valid.
>
> **References:** file:explicit:021c6821d3325cddb7ab2511

> **+1** by `research.0u.final` · 2026-10-11 06:03:00 EDT
> **Observed since:** 2026-10-11 05:50:00 EDT
>
> Independent evidence from the daily-stats lead consolidation (2026-10-11): the walk has moved on again since this task was filed. bob-cli docs/freshness.md:461 (schema 13) and bob-ledger-tools FRESHNESS_TIER_ORDER (src/100-freshness-evaluate.js:680, bob-plugins 6a5178c) now use nine groups PRE → NEW → PROJECTS → PENDING → NEXT → RECURRING → TICKLER → ROTTEN → POST; schema 13 REMOVED the REFERENCES tier (references now walk through ordinary tiers). decisions:review-walk-is-tiered still lists REFERENCES and no RECURRING. So this task's 'ten tiers' glossary target is now wrong (should be nine), and bob-cli-3y's REFERENCES-tier proposal is obsolete. Impact: memory readers (e.g. stats/journal designs that key on tier names) get a wrong roster.
>
> **References:** file:explicit:e12b6cf492ab0f54b606e65e

> **+1** by `research.0u.linker.w0` · 2026-10-11 06:39:47 EDT
> **Observed since:** 2026-10-11 06:22:17 EDT
>
> Also stale: the roster still lists a REFERENCES tier, which schema 13 removed (docs/freshness.md; FRESHNESS_TIER_ORDER in bob-ledger-tools 100-freshness-evaluate.js is pre,new,projects,pending,next,recurring,tickler,rotten,post). Found while planning daily stats, whose review journal records the evaluator tier strings verbatim.

> **+1** by `bob-cli-a0.land` · 2026-10-20 17:40:02 EDT
> **Observed since:** 2026-10-20 17:03:55 EDT
>
> Independent report from bob-cli-a0.land (proposed by bob-cli-a0.8 note #1 and bob-cli-a0.9 note #1). The stale roster is now public. On bob-cli master c300239c, the generated public glossary page docs/reference/glossary.md:252 (https://bobs-org.github.io/reference/glossary/, rendered from glossary:task-freshness) still lists PRE -> NEW -> PROJECTS -> PENDING -> NEXT -> TICKLER -> REFERENCES -> ROTTEN -> POST. Line 146 still names a REFS footer abbreviation. The current contract docs/freshness.md (schema 14; lines 19, 414, 495-497) and src/native/freshness/state.rs Tier both say the nine current groups are PRE -> NEW -> PROJECTS -> PENDING -> NEXT -> RECURRING -> TICKLER -> ROTTEN -> POST. They also say schema 13 removed the REFERENCES tier: references use ordinary freshness. So the memory update must add RECURRING and also drop REFERENCES (nine groups, not ten), then run just docs-gen so the public glossary and decisions pages refresh.

## References

- file:explicit:021c6821d3325cddb7ab2511
- file:explicit:e12b6cf492ab0f54b606e65e

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5q: Record the due-occurrence RECURRING walk contract in decision and freshness memory [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:65--2][1] | Need to compare this open memory task with the skipped freshness-policy updates | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-d7.4--1][3] | Confirm authorized close of bob-cli-5q and bob-cli-6c from this phase | 1 |
| read-by | [agent:research.0u.final][4] | Check whether stale RECURRING/REFERENCES roster is already reported | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.65.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.4.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0u.final/README.md

<!-- sase:referenced-by:end -->
