# Bead: bob-cli-dp — Backlog batch B5: external sidecar validation, continuation obligations, reinstall overrides, and core Clippy

[Bead Pages](../README.md) / bob-cli-dp

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-df.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.land.md) · **Assignee:** `bob-cli-dp.land`
**Created:** 2026-10-28 11:23:29 EDT · **Closed:** 2026-10-28 15:30:25 EDT
**Plan:** [202610/backlog\_batch\_b5.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b5.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/backlog_batch_b5.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b5.md

<!-- sase:links:end -->

## Description

Resolve bob-cli-dg, bob-cli-dh, bob-cli-di, and bob-cli-dn with reproducible verification, then continue the bounded backlog chain.

## Notes

[2026-10-28T18:26:31Z · bob-cli-dp.land] LAND AUDIT and complete proposal triage before remaining-work tale: Read dp and every note on dp.1-dp.4, original tasks dg/dh/di/dn, plan:202610/backlog_batch_b5.md and dp.1 design plan:202610/external_sidecar_validation.md. No DECISIONS were configured. Audited actual source and commits SASE e6d44254b0 (all five nested override helpers forward venv/core), a5cb6724b2 (both continuation bootstrap paths transfer baseline, discovery markers and successor audit; real Git monitor E2E checks inherited obligation, commit and protected bytes), 7531093713 (registered-project plans clone then local record, idempotency/failure policy, nested read resolver), core ed8328f9 (thread-local test env plus all changed readers and tests). Fresh fetch: SASE d12d712e79 and core ed8328f9 equal origin/master. Core has no later non-epic commits; reviewed SASE post-start Footprint export/import/pin and Justfile exemptions, thin snapshot packs, and test splits. Their changes preserve this work; snapshot path exclusions retain nested repo boundaries. Bob source drift is unrelated to these external-only changes. Confirmed core governed check a1a04aa7d44e17653dcb9387a8718271 exit 0 / 519484 ms; no fresh gate claimed. Required combined acceptance remains open, so dg/dh/di/dn and dp are not closed yet.

Every PROPOSED FOLLOW-UP disposition:
(1) dp.1 note #1 tier-3 unmanaged provider refs: declined new task; explicitly outside its accepted registered-project design, no concrete broken supported scenario established, and no feature wish list.
(2) dp.1 note #1 nested general store vs owner-anchor: declined new task; host-scoped bead/plan writes are an explicit design invariant. Only read-only checkout validation changes.
(3) dp.1 note #1 SASE_SDD_PLANS_DIR leak: retained as remaining dp integration work, not filed separately. Independently reproduced at d12d712e79 using PYTHONPATH=src python3 to call _resolve_committed_plans_root: from the provisioned external SASE checkout it selects the host Bob plans. src/sase/scripts/validate_committed_plans.py:40-42 takes the host env before any checkout context. Its required check stage must consume the new nested plans read context. The remaining tale will cover inherited env, unset env, subdirectories, unprovisioned fail-closed behavior and preserved primary/numbered semantics.
(4) dp.1 note #1 stale published sase-core-rs 0.42.7: declined a separate task on current evidence. dp.3 deliberately preserves the published pin when no local core/wheel was requested, so absent ../sase-core is expected fallback, not an override regression. The recorded 87 failures are not acceptance evidence. Remaining verification must explicitly select the opened core via SASE_CORE_DIR, inspect installed version/source provenance, then rerun focused suites and the governed check. Reclassify only if a selected local source is downgraded or another independently demonstrated defect remains.
(5) dp.3 note #2 private _RecoveryAssessment: filed sized CI task bob-cli-dt, now ready, after same/all-type searches, last-week sweep, cv read and active-epic check. Current _failed_close_recovery_snapshots.py imports the private class defined in _failed_close_recovery_assess.py; pre-B5 dcb7d2a6e7 introduced it and clean witness 13ea2a464abef73b3eab4bfee9e624d7 proves it unrelated. cv note claiming public visibility is not reflected in current source. No duplicate task or causal active host epic. Later dp.4 notes report this same issue, not another proposal.

sase bead epic-symbols bob-cli-dp reports none. Canonical parent_id is null. A bounded medium tale will integrate committed-plan validation, verify with the explicit local core, and perform this epic closeout itself; it must not wait for its own future commit. After dp closes and plan:202610/backlog_batch_b5.md is marked done, its documented successor rule still requires the next bounded backlog epic proposal.

[2026-10-28T19:30:25Z · bob-cli-dp.land] B5 combined acceptance. Integration: committed-plan validation now prefers nested_repo_open_plans_root before env/store so inherited SASE_SDD_PLANS_DIR cannot redirect a nested checkout to host plans. Live from the opened SASE checkout, nested_repo_open_plans_root and _resolve_committed_plans_root selected checkout-local sase/repos/plans while host SASE_SDD_PLANS_DIR still named bob-cli plans. Validators: sase plan links validate 5589 files / 12 warnings; validate_committed_plans 5589 files, 0 errors, 643 warnings; .venv/bin/sase validate passed including plan-links. Focused nested/committed tests 17/17. B5 suites 119 via 55a8d56551f655ca2eb290dd714be18f and 08ed12a7a1aace961c08816513c9d24f. Explicit SASE_CORE_DIR install-venv b3e48e8685b8ce822cdaa6090a70f3ca; SASE check toolchain sase-core-rs=0.43.0 from core ed8328f91e46. Core governed check ede043dab1d6fc9fb8b8c7cd9720e755 exit 0 / 691461 ms on clean HEAD (dirty 0->0). SASE governed check 5d1634e22bc172fe358db97b9279961f failed/1: fmt/lint/mypy/pyscripts/docs/validate/committed-plans passed; lint(symvision) KNOWN bob-cli-dt; test-scoped NEW flake now bob-cli-dv (isolated node 3/3 pass: d79366e7627ad5290e34d797cb5c6a7a, f02021819c78b654a26d3739e330ddeb, 6d94f3e4d28d96bbaf830bde9189b048). Do not treat that check as green. Porcelain is the three intended SASE files. Core unchanged. epic-symbols: none. parent_id null.

Follow-up dispositions: (1) tier-3 unmanaged provider refs: declined, outside supported registered-project design. (2) nested general store vs owner-anchor: declined, host-scoped writes are the invariant. (3) SASE_SDD_PLANS_DIR leak: fixed in this tale. (4) published sase-core-rs 0.42.7 fallback: declined; explicit local 0.43.0 verified. (5) private _RecoveryAssessment: ready bob-cli-dt. New unrelated flake filed as ready bob-cli-dv.

Closed original tasks dg/dh/di/dn with the evidence above. Next bounded backlog epic is required after this close.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-dp.1](bob-cli-dp.1.md) | Provision the isolated plans sidecar for external SASE validation | ✓ closed | large | 2026-10-28 | 1 | 0 |
| [bob-cli-dp.2](bob-cli-dp.2.md) | Clear the 27 pre-existing Clippy errors on the collision-policy base | ✓ closed | medium | 2026-10-28 | 0 | 0 |
| [bob-cli-dp.3](bob-cli-dp.3.md) | Forward Justfile overrides through the editable reinstall | ✓ closed | medium | 2026-10-28 | 0 | 0 |
| [bob-cli-dp.4](bob-cli-dp.4.md) | Carry opened-repo obligations across monitor continuations | ✓ closed | large | 2026-10-28 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dp: Backlog batch B5: external sidecar validation, continuation obligations, reinstall overrides, and core Clippy [closed]"]
    n1["bob-cli-dp.1: Provision the isolated plans sidecar for external SASE validation [closed]"]
    n2["bob-cli-dp.2: Clear the 27 pre-existing Clippy errors on the collision-policy base [closed]"]
    n3["bob-cli-dp.3: Forward Justfile overrides through the editable reinstall [closed]"]
    n4["bob-cli-dp.4: Carry opened-repo obligations across monitor continuations [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-dp.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dp.1.md) | [bob-cli-dp.1](bob-cli-dp.1.md) | 0 |
| [bbugyi200.athena.bob-cli-dp.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dp.4.md) | [bob-cli-dp.4](bob-cli-dp.4.md) | 0 |
| [bbugyi200.athena.bob-cli-dp.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dp.land.md) | [bob-cli-dp](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dp.3][1] | Need epic DECISIONS and parent scope | 1 |
| read-by | [agent:bob-cli-dp.4--2][2] | Verify the assigned phase is closed and parent beads remain open | 1 |
| read-by | [agent:bob-cli-dw.land][3] | Confirm closed before marking its plan done | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dp.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dp.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
