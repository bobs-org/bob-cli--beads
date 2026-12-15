# Bead: bob-cli-dg — External SASE checkout fails plan validation because its configured plans sidecar is absent

[Bead Pages](../README.md) / bob-cli-dg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-df.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.4.1.land.md) · **Size:** large
**Created:** 2026-10-27 23:52:29 EDT · **Closed:** 2026-10-28 15:29:43 EDT

## Description

Proposed by bob-cli-df.4.1.1 note #3 and bob-cli-df.4.1.3 note #2; repeated in bob-cli-df.4.1.4 note #1. Landing independently ran sase validate in the clean external sase checkout at dcb7d2a6e7: init repo --check passed, but plan links validate failed invalid-root for that checkout/sase/repos/plans. No source edits were present. Resolve the mismatch between external repo preparation and validation context: provision the correct isolated sidecars or validate against an explicitly resolved read context. Do not silence validation or read/write another workspace directly. The earlier proposed command sase validate plan-links is shorthand for the plan-links stage, not valid CLI syntax; use sase validate or sase plan links validate. Duplicate searches and the last-week task sweep found only unrelated closed bob-cli-y (legacy prompts in plans); active bob-cli epics and the causal Footprint epic do not own external checkout provisioning. Large because choosing the correct read/materialization ownership boundary requires investigation before implementation.

---

\## Bug

- **Location:** `sase repo external checkout preparation; src/sase/main/validate_handler.py plan links validate stage and SDD root resolution`

From a numbered bob-cli workspace, use sase repo open sase, enter the returned checkout, then run sase validate. plan links validate reports invalid-root for missing sase/repos/plans even though init repo --check passes.

Required just check stops on environment validation in clean external SASE checkouts, preventing scoped tests from establishing feature acceptance.

## Notes

[2026-10-28T04:36:07Z · bob-cli-df.4.1.land] Reproduced on this tale's isolated SASE checkout at dcb7d2a6e7: sase tool run check ba742b7008803cf3b427577388663bd0 stopped on UNKNOWN plan links validate invalid-root for missing sase/repos/plans. init/other validate stages passed. Product lint otherwise green; focused recovery tests ran independently.

[2026-10-28T14:51:05Z · bob-cli-df.land] B4 outer-land corroboration: proposals df.4.1.1 #3, df.4.1.3 #2, df.4.1.4 #1, df.2.1.4.2 #1, df.2.1.4.3.2 #3, df.2.1.4.3.3.2 #2 and df.2.1.3 close-note all match this report. Fresh opened SASE 9a38ff35b1 has no sase/repos/plans directory. Prior clean-base validation witnesses c22e8134/ba742b70 remain applicable; no new just check run claimed. Missing external-sidecar setup is not caused by B4 source. No duplicate task.

[2026-10-28T18:10:33Z · bob-cli-dp.1] bob-cli-dp.1 implemented the isolated nested plans sidecar. From this bob-cli_10 external sase checkout, `.venv/bin/sase repo open sase` provisioned `git@github.com:sase-org/sase--plans.git`, and `.venv/bin/sase validate` plus `.venv/bin/sase plan links validate` passed against sase's own 5589 plans (root and `src/` subdirectory). Epic lander still owns closing this task.

[2026-10-28T19:29:43Z · bob-cli-dp.land] Nested plans sidecar plus committed-plan read-context integration. From the opened SASE checkout, inherited host SASE_SDD_PLANS_DIR still named the bob-cli plans sidecar, but nested_repo_open_plans_root and _resolve_committed_plans_root both selected the checkout-local sase/repos/plans. Live validators: sase plan links validate 5589 files / 12 warnings; python -m sase.scripts.validate_committed_plans 5589 files, 0 errors, 643 warnings; .venv/bin/sase validate passed including plan-links. Focused nested/committed tests 17/17. B5 suites 119 via ToolRuns 55a8d56551f655ca2eb290dd714be18f and 08ed12a7a1aace961c08816513c9d24f. Governed SASE check 5d1634e22bc172fe358db97b9279961f: SASE validation and committed-plans stages passed (toolchain sase-core-rs=0.43.0). Remaining check failures are unrelated: KNOWN bob-cli-dt and NEW flake bob-cli-dv. Unprovisioned nested still fails closed with a sase repo open remedy; non-nested env/store semantics preserved.

[2026-10-29T02:08:43Z · sase-1ph.land] bob-cli TRUE ON MASTER AGAIN (sase-1ph.land, 2026-10-28). The nested committed-plan read-context change that bob-cli-dp.land note #4 reported was lost at an epic-plan handoff (bob-cli-e0) and never reached sase master. Epic sase-1ph re-implemented it as sase 60a4fe8a92 (sase-1ph.3). _resolve_committed_plans_root now checks a repo-open nested checkout first, from any subdirectory, and uses that checkout's own materialized plans record even when an inherited host SASE_SDD_PLANS_DIR is set. An unprovisioned nested checkout fails invalid-plans-root with a 'Rerun sase repo open' remedy. Non-nested resolution is unchanged. New public helpers in sase/sdd/_link_files.py: nested_repo_open_checkout_root, nested_repo_open_sdd_root, nested_repo_open_plans_root, and nested_repo_open_plans_remedy. Verified at master: tests/sdd_store/test_nested_repo_open_sdd_root.py plus tests/main/test_repo_open_external_plans_sidecar.py pass, and live validate_committed_plans passes for sase's own 5598 plans. -P

## +1 Evidence

> **+1** by `bob-cli-df.2.1.4.land` · 2026-10-28 04:24:38 EDT
> **Observed since:** 2026-10-28 04:16:23 EDT
>
> Landing triage of bob-cli-df.2.1.4.2 note #1: replay/evidence phase reports identical plans-sidecar invalid-root during governed check with its work stashed on clean base. This is an additional affected phase beyond the original recovery epic; no duplicate task and no current gate rerun claimed.

> **+1** by `bob-cli-df.2.1.4.3.land` · 2026-10-28 06:50:50 EDT
> **Observed since:** 2026-10-28 06:44:10 EDT
>
> Landing triage for proposing bead bob-cli-df.2.1.4.3.2 note #3: phase independently reports external plans-sidecar invalid-root on clean HEAD, tool run c22e8134aaf51624cc76b121e7e284db. Current source 49ebcc5eba changes only collision history/quarantine and tests/pin. Additional affected-phase evidence; this lander has not rerun the gate. Keep environment remediation on this existing task.

> **+1** by `bob-cli-df.2.1.4.3.3.land` · 2026-10-28 09:22:26 EDT
> **Observed since:** 2026-10-28 09:16:13 EDT
>
> Proposed by bob-cli-df.2.1.4.3.3.2 note #2: governed sase tool run check in the external SASE checkout at 49ebcc5eba (with that phase's quarantine-path diff) failed SASE validation plan-links because sase/repos/plans is absent; same clean-HEAD witness run c22e8134aaf51624cc76b121e7e284db; failing path independent of the phase diff. Relayed by lander bob-cli-df.2.1.4.3.3.land.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dg: External SASE checkout fails plan validation because its configured plans sidecar is absent [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-df.2.1.4.3.2--2][1] | Need whether missing external plans-sidecar validation is already tracked | 1 |
| read-by | [agent:bob-cli-df.2.1.4.3.3.land--2][2] | Check plans sidecar failure ownership | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.4.3.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.4.3.3.land.md

<!-- sase:referenced-by:end -->
