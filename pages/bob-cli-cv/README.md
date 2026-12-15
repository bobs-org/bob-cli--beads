# Bead: bob-cli-cv — SASE phase finalization failure after close discards the phase's tracked edits; relaunch had to recover from a partial stash

[Bead Pages](../README.md) / bob-cli-cv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ct.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ct.land/README.md) · **Size:** large
**Created:** 2026-10-26 21:52:00 EDT · **Closed:** 2026-10-28 11:19:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ct.3][1] | phase whose verified work was lost by the failed finalization |
| related | [bead:bob-cli-dn][2] | Adjacent finalization defect: closed phase claims work not on master, different root cause (failed reset vs missing opened-repo obligation) |
| related | [bead:bob-cli-ei][3] | Phase finalization failure that discarded tracked edits; possible shared finalizer failure path |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ct/bob-cli-ct.3.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dn/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ei/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `SASE runner phase finalization / relaunch reset (sase project); observed on bob-cli workspace for bead bob-cli-ct.3`

Proposed by phase bead bob-cli-ct.3 (note #6) and recorded by epic bob-cli-ct's land agent.

What happened on athena, 2026-10-26 (all times EDT):

1. Agent bob-cli-ct.3--7 finished phase bob-cli-ct.3: it implemented `bob ref recatalog` and its wiring, ran the athena backfill (three vault commits), passed `just check` and `just docs-check`, and closed the bead at 20:28.
2. Its continuation artifact `file:explicit:86b647eb0231399b6d91fda6` ended `failed`. No implementation commit landed: origin/master stayed at 115a3610, which has no `ref recatalog`.
3. The reflog shows master resets at 20:33. Stash 3454bb0eb6bd35f0bc4f68c0e0cf8cfb190c6dac (20:34) kept only the three previously untracked files (pdf_links.rs, recatalog.rs, tests/cli/ref_library/recatalog.rs). Every tracked integration edit was lost: CLI dispatch, help, completion, catalog, doctor, attach, and docs.
4. Relaunch bob-cli-ct.3 (launched against the closed bead) and two further continuations (--1, --2) had to recover the stash, recreate the lost wiring, and re-verify. The work finally landed as 42abfa70 at 21:36.

To reproduce, read the bob-cli-ct.3 notes (#3 to #10) and the artifacts linked to that bead (`file:explicit:68a06d5d2a81c40e1cc9c3e1` is the recovered pre-verification patch).


When finalization fails after a phase agent closes its bead, the agent's completed tracked edits are silently discarded. The closed bead then claims work that is not on master, and recovery took three extra agent runs (about 1 h 10 m). Two fixes are likely needed in the SASE runner (sase project), not in bob-cli: order finalization so a bead is not left closed without a landed commit, and preserve the full dirty tree (tracked and untracked) before any reset.

## Notes

[2026-10-27T18:42:43Z · 14v] TRIAGE 2026-10-27 (related sase work, not a duplicate): sase epic sase-1oh (plan 202610/failed_stitch_bead_recovery.md, with the follow-up tale 202610/finish_failed_close_recovery.md for sase-1oh.4.1; commits eb365afe30, 3355eb275c, 3f0044196d on 2026-10-26/27) implements failed-close recovery. It reopens a bead closed by a run whose stitch failed and writes a structured completion-failure fact plus a STITCH FAILED: note, which matches this task's first fix (no bead left closed without a landed commit). This triage did not confirm the second fix: keeping the full tracked and untracked dirty tree before the relaunch reset. Whoever picks this up should re-check sase master and move or close this bead against the owning sase work.

[2026-10-28T01:21:31Z · bob-cli-dd.land--3] TRIAGE 2026-10-28 (B3 lander, sase daf54c5b2d): first cv fix is landed. Closed sase-yo / sase-1oh.4 reopen beads whose host commit never lands (CompletionFailureRecovered + STITCH FAILED). Follow-ups sase-1on and sase-1oo are suite flakes, not dirty-tree preservation. Remaining cv scope still reproduces in source: prepare_workspace calls run_sase_hg_clean then checkout; vcs_stash_and_clean is git stash push --include-untracked only; reset_replay._reset_leased_checkout still git reset --hard to upstream. Observed failure was reset at 20:33 then a stash of leftover untracked files at 20:34, dropping tracked CLI/docs wiring. No in-progress sase epic (1nv publication/gc, 1om capacity UI; 1oj closed) owns that remaining loss. Keep this bead open for the successor dirty-tree phase; do not close as done against sase-1oh.

[2026-10-28T15:19:05Z · bob-cli-df.land] Full dirty-tree recovery verified at SASE 9a38ff35b1 with 0.43.0 wheel: 67 passed recovery set including TestFailedCloseSnapshots relaunch_cleanup_restores_tracked_and_untracked_bytes, staged binary recoverable, snapshot failure recorded without suppressing reopen; 56 passed rescue/nested (recreate restores dirty nested, preserve sidecar/linked/external, snapshot restores staged/tracked/untracked/conflict). Strict snapshots before abort/reset/cleanup, tracked/staged/untracked/conflict bytes, nested preflight, durable locators, refusal when preservation fails. RecoveryAssessment now public, snapshots import public type. Failed-close reopen alone not relied upon.

## References

- file:explicit:68a06d5d2a81c40e1cc9c3e1

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cv: SASE phase finalization failure after close discards the phase's tracked edits; relaunch had to recover from a partial stash [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][1] | Batch-16 ranking: need full typed body | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
