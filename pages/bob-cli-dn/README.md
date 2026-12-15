# Bead: bob-cli-dn — Continuation agents lose opened-repo commit obligations, stranding external-repo edits after a monitor handoff

[Bead Pages](../README.md) / bob-cli-dn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-df.2.1.4.3.3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.4.3.3.land.md) · **Size:** large
**Created:** 2026-10-28 09:25:10 EDT · **Closed:** 2026-10-28 15:30:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cv][1] | Adjacent finalization defect: closed phase claims work not on master, different root cause (failed reset vs missing opened-repo obligation) |
| related | [bead:bob-cli-df.2.1.4.3.3.2][2] | Phase whose opened-repo sase edits were stranded by the continuation finalizer |
| related | [bead:bob-cli-e0][3] | dn fixed opened-repo obligation inheritance for monitor-handoff continuations; this is the same stranding class for plan-propose handoffs |
| related | [bead:bob-cli-l1][4] | Earlier opened-repo commit-obligation loss across a monitor handoff; adjacent root cause in the same final-declaration carry path |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cv/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-df/bob-cli-df.2.1.4.3.3.2.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e0/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-l1/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `SASE host finalizer: opened-repo obligation discovery for continuation agents (sase repo log attribution vs finalizer_baseline opened_repo scope)`

Observed on athena, 2026-10-28 (times EDT), discovered by lander bob-cli-df.2.1.4.3.3.land:

1. Phase agent `bob-cli-df.2.1.4.3.3.2` opened two external repos with `sase repo open`
   (`gh:sase-org/sase-core` and `sase`) at 08:09, and edited the opened `sase` checkout
   (core pin bump plus quarantine path fixes and tests: 4 files, +220/-1).
2. A monitored command handed the turn to continuation agent `bob-cli-df.2.1.4.3.3.2--1`
   (run 20261028085932). It finished the work, recorded notes, and closed the phase bead
   at 09:09.
3. The continuation's `finalizer_baseline.json` lists both opened repos (scope
   `opened_repo`, sase head 49ebcc5eba). But its `final_context.json` has
   `obligations: []` and `repository_evidence: []`, and `final_context_host.json` has
   `repositories: []`. The commit finalizer reported `success`, but
   `commit_results.json` holds only three beads-sidecar commits.
4. `sase repo log --agent bob-cli-df.2.1.4.3.3.2--1` shows zero open events. All opens
   are attributed to the predecessor agent name, so the continuation never received the
   opened-repo obligation.
5. Result: the closed phase claims work that is not on any branch. sase origin/master
   still pins sase-core 00fe29d5. The diff survived only as dirty files in the released
   workspace's external checkout, and a new agent was already STARTING in that workspace
   at 09:18.

Evidence: `file:explicit:e79819a22e42975e194405f7` (finalizer context, baseline, result,
and commit results), `file:explicit:ab5d6c3294bc3abbcfb7bf7b` (the stranded diff).

To reproduce: open an external repo with `sase repo open` in a SASE agent, edit it, end
the turn through a `/sase_monitor` handoff, and let the continuation agent finish and
declare. The continuation's final context omits the opened repo, and the edits are left
uncommitted.


Silent loss of verified work, plus closed beads claiming work that is not on any
branch. Every multi-turn agent that edits a repo opened with `sase repo open` is
exposed; cross-repo epic phases that pin sase-core and edit sase are the usual case.
The land agent had to discover the loss, rescue the diff from another workspace before
that workspace was reused, and send the work back through a new tale.

## Notes

[2026-10-28T14:51:17Z · bob-cli-df.land] B4 outer-land reviewed the proposing nested land audit df.2.1.4.3.3 #1 and this typed repro. The stranded quarantine diff is now actually committed as SASE d0358b874f and integrated at 9a38ff35b1, so B4 implementation recovery is complete. The underlying continuation obligation-discovery defect remains this independent task; no new reproduction or duplicate task. The remaining B4 tale must reopen external repos on each continuation before finalization.

[2026-10-28T19:30:21Z · bob-cli-dp.land] Continuation opened-repo obligation inheritance landed in SASE a5cb6724b2. Both continuation bootstrap paths transfer baseline, discovery markers, and successor audit; real Git monitor E2E checks inherited obligation, commit, and protected bytes. This closeout reopened sase, gh:sase-org/sase-core, and plans so host discovery sees the obligations. Focused B5 suite ToolRuns 55a8d56551f655ca2eb290dd714be18f and 08ed12a7a1aace961c08816513c9d24f include test_monitor_continuation_finalizer_obligations.py, test_followup_commit_finalizer_inheritance.py, test_run_agent_runner_bootstrap_baseline.py, and the llm_provider commit-finalizer inheritance/external/baseline/resume-provenance tests.

## References

- file:explicit:e79819a22e42975e194405f7
- file:explicit:ab5d6c3294bc3abbcfb7bf7b

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dn: Continuation agents lose opened-repo commit obligations, stranding external-repo edits after a monitor handoff [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dp.4--2][1] | Verify the assigned phase is closed and parent beads remain open | 1 |
| read-by | [agent:bob-cli-e6.land][2] | Compare e6 land--4 stranded bob-plugins/plans edits with dn's fixed root cause | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dp.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e6.land/README.md

<!-- sase:referenced-by:end -->
