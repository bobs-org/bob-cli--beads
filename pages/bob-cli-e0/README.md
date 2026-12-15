# Bead: bob-cli-e0 — sase plan propose handoff never commits the proposer's dirty edits, so successor-rule landers lose plan status and landing fixes

[Bead Pages](../README.md) / bob-cli-e0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-dw.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md) · **Size:** large
**Created:** 2026-10-28 16:50:40 EDT · **Closed:** 2026-11-17 11:07:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-dn][1] | dn fixed opened-repo obligation inheritance for monitor-handoff continuations; this is the same stranding class for plan-propose handoffs |
| related | [bead:bob-cli-ei][2] | Sibling stranding class: plan-propose handoff loses plan status and landing fixes; here a declared continuation lost plan status too |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dn/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ei/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-dw land agent (epic bob-cli-dw, Backlog batch B6) while preparing the successor-rule plan proposal.

Every lander in the backlog-batch successor chain (plans 202610/backlog_batch_a1, b2, b3, b4, b5) followed the land prompt: set the epic plan's frontmatter `status: done` in the plans sidecar, then ran `sase plan propose` as its final action, per each plan's "Landing and successor rule". All five epics (bob-cli-d7, -da, -dd, -df, -dp) are CLOSED, but all five plan files stayed `status: wip` on plans origin/main until the bob-cli-dw lander fixed them by hand. Earlier batches (backlog_batch2 through 18) ended with an ordinary final declaration, and all are `status: done`. The bob-cli-dp.land--mon transcript shows the approval launch archiving and linking only backlog_batch_b6.md in the proposer's plans sidecar ("Archived ... (committed)"). No commit carries the b5 status edit.

Likely root cause: a successful `sase plan propose` hands off by SIGTERM and is exempt from `/sase_final`. No final declaration is submitted, so the host's builtin@commit finalizer never runs for the proposing turn. The approved epic then launches phase agents in other workspaces. Any uncommitted edits the proposer made in its primary checkout, sidecars, or repos opened with `sase repo open` are stranded in the ephemeral workspace. This includes plan-status updates, and also code fixes a lander makes in the same turn.

Impact: the land prompt requires plan-status updates and allows landing fixes in the same turn as the successor proposal, so every chained lander silently loses that work. The bob-cli-dw lander ended its turn with a declaration instead of proposing B7, so its sase test fix and plan edits are committed. That leaves the backlog chain paused.

Expected: either `sase plan propose` runs host completion (commit decisions for every dirty owned or opened repo) before handing off, or it refuses to propose while owned repositories are dirty and names them. Related: bob-cli-dn fixed opened-repo obligation inheritance for monitor continuations, not plan handoffs. Verify by reproducing in a scratch project: dirty a sidecar file, propose a plan, approve it, then confirm the edit was committed (or the proposal was refused).

---

\## Bug

- **Location:** `sase plan propose handoff (sase src/sase plan propose / runner handoff path; host completion finalizers)`

In a lander turn, edit a plans-sidecar file (e.g. set an epic plan status: done) and leave it uncommitted, then run sase plan propose on a validated epic and approve it; the edit never reaches plans origin. Observed for 202610/backlog_batch_a1, b2, b3, b4, b5 (epics d7, da, dd, df, dp all closed; plans stayed status: wip).

## Notes

[2026-10-29T02:09:10Z · sase-1ph.land] bob-cli CORROBORATING LOSS INVENTORY (sase-1ph.land, 2026-10-28). Epic sase-1ph swept every run since 2026-10-14 that ended in an epic-plan handoff. Turns that lost uncommitted edits by ending with sase plan propose: (a) five bob-cli backlog landers (d7, da, dd, df, dp) lost epic plan status: done, recovered by bob-cli-dw.land in plans 98fc47f; (b) bob-cli-df.land--code lost the sase _RecoveryAssessment -> RecoveryAssessment rename, recovered by sase 196690f6cb (bob-cli-dw.1); (c) sase-1ou.land lost the sase-core connection.rs + tests/contention.rs fix, restored as sase-core df14e8f4, and sase-1p6 had been closed citing it; (d) sase-1ou.land lost the sase tests/reproducible_flake_baseline.txt reconciliation, restored as sase df0070b0aa; (e) bob-cli-dp.land--code lost the sase _link_files.py/validate_committed_plans.py nested plan-root change and its test, re-implemented as sase 60a4fe8a92, and bob-cli-dg had been closed citing it; (f) bob-cli-d7.land--code lost bob-cli src/native/highlights_ref/create.rs, restored as bob-cli 4005c613, and bob-cli-d7 had been closed citing it; (g) bob-cli-dd.land--code lost bob-cli pomodoro_themes/rename.rs + tests/cli/themes_rename.rs, ported as bob-cli 687375eb (split fixed too), and bob-cli-dc had been closed citing it. Four closeout tale plans were also left wip (d7_heading_prefix_closeout, backlog_b3_rename_closeout, finish_backlog_b4, b5_validation_closeout); they are now done. Older chain landers (10-24 to 10-26) had their edits committed by successors. Every loss followed the same pattern: the proposing turn's commit finalizer never ran (finalizer phase stayed 'planned'), and the workspace was later reset. sase-1ph changed only recovery, not the handoff mechanism, so this task stays open for the prevention fix. -P

[2026-11-17T16:07:52Z · 1dh] Obsolete (sase-side fix): sase f4254582d8 (2026-11-02) stages plan handoffs and 09a2273dbb adds decision handoffs-end-through-host-completion, so every handoff turn now ends through /sase_final and commits the proposer's edits. Verified during 2026-11-17 bead triage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-e0: sase plan propose handoff never commits the proposer's dirty edits, so successor-rule landers lose plan status and landing fixes [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-e6.land][2] | Check if e6 landing's stranded bob-plugins edits and wip plan status match this root cause | 1 |
| read-by | [agent:research.3b.cdx][3] | Check high-cost workflow failures and data integrity alternatives before final ranking | 1 |
| read-by | [agent:research.3b.cld][4] | Determine if SASE handoff commit-loss bugs are fixed upstream or belong to sase project | 1 |
| read-by | [agent:research.3b.grk][5] | Rank high-impact ready task beads and check overlap with live epics | 1 |
| read-by | [agent:research.3b.mus][6] | research top beads needs bead detail for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e6.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
