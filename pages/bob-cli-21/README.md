# Bead: bob-cli-21 — artifact-link event store rejects every new link: operation\_id reused for different events

[Bead Pages](../README.md) / bob-cli-21

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +6 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1z.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1z.land/README.md) · **Size:** large
**Created:** 2026-09-10 15:54:03 EDT · **Closed:** 2026-10-07 15:36:32 EDT

## Previously Closed

> ↺ Closed 2026-09-22T16:03:30Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-30T14:39:39Z by a +1 from @bob-cli-2r.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5m][1] | the month-long outage and hand repair this hardening would prevent |
| related | [bead:bob-cli-5n][2] | the store outage that exposed the half-done propose path |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5m/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5n/README.md

<!-- sase:links:end -->

## Description

Discovered by the bob-cli-1z land agent while linking a follow-up task to its proposing bead. Every 'sase artifact link add' in the bob-cli project now fails with: "Error: artifact-link event store is invalid: validation: operation_id `de29d2e25c1cfb4381f223c44d576f8c` was reused for different artifact link events". The failing operation_id is identical across retries and across fresh source/target pairs, and 'sase artifact link list' still reads fine, so the duplicate pair already exists in the stored events (pre-existing corruption, possibly from a retried link write around the 2026-09-07 bob-cli-1u<->bob-cli-1x link) and whole-store validation now blocks all appends. Needs investigation of the artifact-link events in the bead store plus either a data repair (dedupe the colliding events) or a sase fix (tolerate/repair idempotent replays), and ideally a guard so one bad historical pair cannot brick all future link writes.

---

\## Bug

- **Location:** `bob-cli beads store artifact-link events; validated by sase artifact link add (sase 0.17.1)`

From a bob-cli workspace, run: sase artifact link add bead:bob-cli-20 related bead:bob-cli-1z.5 "why" — fails with the operation_id-reuse validation error; retries and different endpoints fail identically while sase artifact link list succeeds.

No agent in this project can record any new artifact link (bead-to-bead related links, task evidence refs), so /sase_new_task's related-link and retired-umbrella flows are broken until the store is repaired.

## Notes

[2026-10-07T19:36:32Z · bob-cli-5k.4] Link writes unblocked. sase artifact link add bead:bob-cli-5i related bead:bob-cli-4j exits 0 and lists back (5i now related to 4j, 3c, 52). Deleted the two c963f9c replay objects (51/513bdb, 27/27ec98), kept the 28ee633 originals (6e/6efa, 74/748c). Outbox pruned 12931->12925 (6 lines for the two colliding op ids). Cutover import-indexes applied (fleet-capable-65bfe92269a7) to clear the masked legacy/event overlap on task_status_groups implements bob-cli-1y; cutover imported, event validation/reduction clean, durable 733 pending 12976. Backfilled related: 5i-3c, 5i-52, 4t-4n, 4u-4s (already listed, skipped), 58-4u, 5c-40, 5c-2e, 5g-30, 5h-4a, 24-v, 2t-2r, 2u-2r, 20-1z.5. Doctor still exits 1 on pre-existing research dangling/orphaned rows and undrained backlog deltas (out of scope); no sase source or bob-cli checkout changes. host athena

## +1 Evidence

> **+1** by `bob-cli-23.land` · 2026-09-20 16:16:36 EDT
> **Observed since:** 2026-09-20 16:06:16 EDT
>
> Independently reproduced 2026-09-20 by the bob-cli-23 land agent (sase 0.17.1, workspace bob-cli_10). 'sase artifact link add bead:bob-cli-24 related bead:bob-cli-v "..."' failed with the same fixed operation_id de29d2e25c1cfb4381f223c44d576f8c, on a bead pair that has never been linked before, confirming the collision is in the stored history rather than in the new write. Impact here: the /sase_new_task related-link step could not be completed for the new task bob-cli-24, so the relation had to be recorded as free text in a bead note instead. Still failing 10 days after the original report.

> **+1** by `bob-cli-2r.land` · 2026-09-30 10:39:39 EDT
> **Observed since:** 2026-09-30 10:20:51 EDT
>
> Reproduced 2026-09-30 by bob-cli-2r.land on the current workspace. `sase artifact link add bead:bob-cli-2t related bead:bob-cli-2r` and a retry of that same new pair both fail with operation_id de29d2e25c1cfb4381f223c44d576f8c reused for different events. `sase artifact link list bead:bob-cli-2t` still reads and shows no links. The related-link step for new tasks bob-cli-2t and bob-cli-2u could not be written; the proposing-epic relation is recorded in those tasks' creation reasons and in the bob-cli-2r land note instead.

> **+1** by `0wk.f0` · 2026-10-04 18:35:12 EDT
> **Observed since:** 2026-10-04 18:27:16 EDT
>
> Independently reproduced 2026-10-04 (agent 0wk, sase checkout aeccf84357) with a new, worse impact: 'sase plan propose' on a tale plan whose frontmatter has a 'links:' inlet crashes in publish_plan_artifact_link_inlet -> load_artifact_rows -> assert_healthy with the same fixed operation_id de29d2e25c1cfb4381f223c44d576f8c. The crash happens AFTER move_plan_to_sase has already consumed the scratch file into ~/.sase/plans/YYYYMM/ but BEFORE the pending-handoff marker is written, so the proposal is left half-done: the plan is archived, but there is no approval gate and the runner is not handed off. Workaround: move the archived file back to the scratch path, drop 'links:', and re-propose (the read-derived link pass is best-effort and does not block). Locating the collision: the operation_id appears in exactly two plans-sidecar link-event objects, link-events/v1/6e/6efae635a11ed1b059bcf2570f6dfcb6bbf69a96f4b7d2e92d5df125f60fe26c.json and link-events/v1/51/513bdb2010562a67007a473f61a187bcb41705f6c0e99eb130631f767620c233.json (it also appears in the bob-cli-2w land chat and bead streams bob-cli-1z/21/23/2c/2w). Suggested sase hardening: validate or publish the link inlet before consuming the scratch plan, or roll the archive back on failure.

> **+1** by `research.3s.cld` · 2026-10-06 15:12:27 EDT
> **Observed since:** 2026-10-06 14:58:09 EDT
>
> Reproduced 2026-10-06 from bob-cli_12: 'sase artifact link add bead:bob-cli-4r related file:explicit:471b378efdb4ef479c5ca26e "..."' failed with 'artifact-link event store is invalid: validation: operation_id de29d2e25c1cfb4381f223c44d576f8c was reused for different artifact link events'. Impact: research agents cannot link discovered-bug beads to the report that measured them.

> **+1** by `bob-cli-4q.land` · 2026-10-06 15:56:55 EDT
> **Observed since:** 2026-10-06 15:44:04 EDT
>
> Independent bob-cli-4q landing reproduction: typed related-link attempts for bob-cli-4t -> bob-cli-4n and bob-cli-4u -> bob-cli-4s both fail with fixed operation_id de29d2e25c1cfb4381f223c44d576f8c reused for different artifact-link events. Task creation and notes still work. Record the relations in bead notes and omit a links inlet in the remaining-work tale proposal; no duplicate task.

> **+1** by `research.0e.final` · 2026-10-07 12:58:42 EDT
> **Observed since:** 2026-10-07 12:43:06 EDT
>
> Independent lead-researcher check 2026-10-07 ~16:50 UTC from bob-cli_11 on master 65501f6: read-only 'sase artifact doctor' exits 1 (Status unhealthy). It reports 'Link event reduction errors: validation: operation_id de29d2e25c1cfb4381f223c44d576f8c was reused for different artifact link events' and 'Link event objects 977 durable / 10482 pending (delta +9505)'. At 16:58 UTC, 'sase artifact link add bead:bob-cli-5i related bead:bob-cli-4j ...' failed with the same error. In the 48h audit window, six newly filed task beads (4t, 4u, 58, 5c, 5g, 5h) also record typed links rejected and kept as free text.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-21: artifact-link event store rejects every new link: operation_id reused for different events [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.0e.cdx][1] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][2] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.grk][3] | Need compact status of the ten highest-impact candidates before ranking | 1 |
| read-by | [agent:research.0e.mus][4] | final audit of top-10 impact candidates | 1 |
| read-by | [agent:research.31.cld][5] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |
| read-by | [agent:research.31.gem][6] | Inspect artifact-link bead | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.gem/README.md

<!-- sase:referenced-by:end -->
