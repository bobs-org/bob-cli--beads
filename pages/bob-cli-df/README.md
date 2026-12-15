# Bead: bob-cli-df — Backlog batch B4: catalog count, artifact-link quarantine, propose inlet, and dirty-tree preservation

[Bead Pages](../README.md) / bob-cli-df

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-dd.land--3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dd.land.md) · **Assignee:** `bob-cli-df.land`
**Created:** 2026-10-27 21:24:44 EDT · **Closed:** 2026-10-28 11:19:20 EDT
**Plan:** [202610/backlog\_batch\_b4.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b4.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/backlog_batch_b4.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b4.md

<!-- sase:links:end -->

## Description

Resolve bob-cli-de, bob-cli-5m, bob-cli-5n, and the remaining bob-cli-cv dirty-tree loss with reproducible verification, then continue the bounded backlog chain.

## Notes

[2026-10-28T06:01:00Z · bob-cli-df.2.1.land] DISCOVERED ISSUE from bob-cli-df.2.1.land, based on df.2.1.3 close note and current source at SASE a9abdd5c97: sibling recovery commit dcb7d2a6e7 added src/sase/finalizers/_failed_close_recovery_snapshots.py:11 importing private _RecoveryAssessment from _failed_close_recovery_assess.py. Phase df.2.1.3 reports just check rejecting that exact cross-file private import, and it remains in current source. This belongs to the still-active B4 epic via df.4, not artifact-link collision quarantine; resolve visibility/import ownership and verify Symvision during B4 landing. No new task and no code fix in the quarantine audit.

[2026-10-28T08:24:42Z · bob-cli-df.2.1.4.land] DISCOVERED ISSUE corroboration from bob-cli-df.2.1.4.land: proposing phase bob-cli-df.2.1.4.2 note #2 again reports Symvision private _RecoveryAssessment import, KNOWN witness 13ea2a464abef73b3eab4bfee9e624d7. Current SASE ac23f63ee4 still has the sibling recovery import from dcb7d2a6e7. Existing B4 note #1 is the causal owner; do not charge it to quarantine repairs. No duplicate task.

[2026-10-28T10:50:54Z · bob-cli-df.2.1.4.3.land] DISCOVERED ISSUE corroboration from bob-cli-df.2.1.4.3.land: proposing bead bob-cli-df.2.1.4.3.2 note #4 again reports KNOWN Symvision private _RecoveryAssessment import, witness 13ea2a464abef73b3eab4bfee9e624d7. Existing notes #1/#2 and sibling df.4 own the causal dcb7d2a6e7 recovery change. No new task or quarantine-scope repair; preserve B4 landing ownership.

[2026-10-28T13:22:30Z · bob-cli-df.2.1.4.3.3.land] DISCOVERED ISSUE corroboration from bob-cli-df.2.1.4.3.3.land: proposing phase bob-cli-df.2.1.4.3.3.2 note #1 again reports the Symvision private _RecoveryAssessment import failing sase tool run check in the external SASE checkout at 49ebcc5eba plus its quarantine-path diff; tool-run triage KNOWN witness 13ea2a464abef73b3eab4bfee9e624d7; the failing file is untouched by the epic diff. No new task created; this epic's sibling recovery still owns it.

[2026-10-28T14:53:27Z · bob-cli-df.land] LAND AUDIT / FOLLOW-UP TRIAGE before remaining-work tale (bob-cli-df.land): audited this epic and all 22 descendants, including every child note (18 PROPOSED FOLLOW-UP entries), original tasks de/5m/5n/cv, and plan:202610/backlog_batch_b4.md. All descendants are CLOSED; all DECISIONS are null; df has no parent_id. No memory or discretionary feature work is authorized. All original tasks remain READY pending final verification/closeout.

SOURCE/COMMITS: bob-cli f236b9f6 includes 035aad56: catalog CLI expects 55, asserts themes-split ID/path, retains schema/protocol 1 and features. SASE 9a38ff35b1 includes inlet rollback 1b1162b313; snapshot 42512dc116, relaunch guards 55ebb614f2, reset/replay 2bb3e813d3, failed-close evidence dcb7d2a6e7, conflict/nested repair c175d66667; and all quarantine adapters through d0358b874f. Core 65546fd2 includes 6613c9bb/f4bf6074/00fe29d5/49870f00. SASE pins 49870f00 exactly. Reviewed production snapshot-before-abort/reset/cleanup, conflict-stage byte capture, nested preservation, durable failure locators and matching regression tests. Quarantine partition is Rust-owned, store blocking health excludes valid quarantine, publication admits by digest and persists rejected bytes before settlement, doctor reports findings, staging/operation path checks and retry tests are present. The previously stranded final quarantine diff is truly committed as d0358b874f.

DRIFT: fetched all three repos and fast-forwarded clean SASE to 9a38ff35b1. Bob's twelve post-035aad56 commits cover theme/config/relation models and docs; none changes catalog leaf count or duplicates this fix. Core's non-epic 31deb0d2/65546fd2 add macro statistics/Footprint transfer, no collision policy changes. SASE post-start non-epic commits are Footprint, ACE/entry splits, a1d1ea04da sidecar convergence, and 9a38ff35b1 publication split. Reviewed project_key forwarding in _artifact_link_commit.py and the split publication orchestration/persistence: collision admission, durable quarantine, and digest receipts remain wired; a static AST inventory found no old publication function/class lost after promotion/move. No additional caller integration required by this review. Latest publisher/outbox tests must run in final verification because the split is newer than child tests.

FOLLOW-UP OUTCOMES via sase_new_task, all recorded before proposing: (1) df.4.1.1 #2, df.4.1.2 #1, df.4.1.3 #1, Footprint part of df.4.1.4 #1, df.2.1.2 #1: decline new stale-exemption work as already resolved. Current Justfile contains only footprint_wire_schema_version/footprint_validate_overlay keyed to open sase-1p1; supplementary disposition on sase-o7. (2) df.4.1.1 #3, df.4.1.3 #2, sidecar part of df.4.1.4 #1, df.2.1.4.2 #1, df.2.1.4.3.2 #3, df.2.1.4.3.3.2 #2, and df.2.1.3 close-note: existing bob-cli-dg; supplementary note, fresh external SASE has no sase/repos/plans. Prior c22e8134/ba742b70 are clean-base witnesses, no fresh gate claimed. (3) df.2.1.1 #1, df.2.1.4.1 #1, df.2.1.4.3.1 #1, df.2.1.4.3.3.1 #1: existing bob-cli-dh; supplementary note, named direct std::env mutations remain in core, no fresh Clippy run claimed. (4) API part of df.4.1.4 #1: declined as stale wheel, current core binding accepts close_provenance and prior recovery tale executed the previously blocked tests with 0.43.0. (5) df.2.1.4.2 #3: existing bob-cli-di; supplementary source corroboration, bare nested just _core-overrides-arg still loses explicit outer settings. Use inherited SASE_CORE_DIR and verify wheel for this tale. (6) nested lander's df.2.1.4.3.3 #1 obligation-loss discovery: existing bob-cli-dn; noted that stranded code is now committed, but underlying host discovery defect is independent. Reopen external repos on each continuation to keep this turn's commit obligations visible. No duplicate tasks or new tasks.

REMAINING EPIC WORK: df notes #1-4 and proposing df.2.1.4.2 #2, df.2.1.4.3.2 #4, df.2.1.4.3.3.2 #1 (also df.2.1.3 close-note) are NOT unrelated at B4 scope. SASE dcb7d2a6e7 introduced _failed_close_recovery_snapshots.py importing private _RecoveryAssessment from _failed_close_recovery_assess.py; it remains at 9a38ff35b1 (definition line 52, import line 11). Existing Symvision witness 13ea2a464abef73b3eab4bfee9e624d7. Make this genuinely cross-module type public, update references, and verify full recovery plus current quarantine/propose paths and required just check. This is bounded medium tale work, no new Rust commit/pin dependency. epic-symbols bob-cli-df is empty in host and opened SASE. No production edits or fresh test/gate pass in this audit; current SASE venv absent. Epic remains open until repair, verification, original task closes, epic close, post-close symvision, plan done, and B4's mandatory successor proposal. Never force a successful close or wait for the tale's own future commit.

[2026-10-28T14:56:57Z · bob-cli-df.land] Remaining-work tale prepared: sase_plan_finish_backlog_b4.md, tier tale / size medium. It repairs only the cross-module RecoveryAssessment visibility violation, verifies existing recovery/quarantine/propose/catalog acceptance against current drift, then closes de/5m/5n/cv and df normally, retires any epic symbols, runs post-close Symvision, marks plan:202610/backlog_batch_b4.md done, checks the absent parent link, and proposes the mandatory bounded backlog successor. No own-commit/CI dependency and no parent_bead on the tale. Validation with --explain and revalidation without it both pass with zero warnings. All follow-up triage is already recorded in the preceding audit note and existing task notes. No production code edited or fresh just check pass claimed. Submitting via sase plan propose; B4 remains open for this tale to finish.

[2026-10-28T15:19:20Z · bob-cli-df.land] B4 landing complete. Repair: renamed _RecoveryAssessment to RecoveryAssessment in src/sase/finalizers/_failed_close_recovery_assess.py (class, 6 constructors, 2 annotations) and updated production import/annotation in _failed_close_recovery_snapshots.py plus test import/usage in test_finalizers_failed_close_recovery_retry.py. Production consumer (capture_failed_close_snapshots) justifies public; no pragma, epic exemption, alias, or test-only consumer. Symvision private-import error gone (was: _RecoveryAssessment in assess file); verified via just _lint-symvision before/after.

Tests: 67 passed recovery+plan (snapshots, retry, landing, controls, close, handoff, copy-skew, quarantine paths/outbox recovery, plan formatting/metadata/handler); 56 passed rescue/nested/sdd; 75 passed publisher/quarantine/outbox/store/doctor; bob-cli cargo test --test cli catalog 20 passed (55 entries, themes-split, protocol 1). Binding verified: SASE_CORE_DIR set, 0.43.0 wheel, artifact_link_collision_partition schema 1 OK, bead_close(close_provenance=...) intact.

Source/drift: bob-cli 8852f7bf verified (origin 8f311dab docs-only glossary, no leaf); core 65546fd2 contains 49870f00 repair, pin preserved; SASE 9a38ff35b1 with quarantine d0358b874f, inlet 1b1162b313, snapshots 42512dc116/55ebb614f2/2bb3e813d3/dcb7d2a6e7/c175d66667. Post-audit drift: SASE bb9115b4e0 capture split (facade + source/payload/common, tests retargeted, public-names only) is refactor, no policy change; not adopted. Publication split modules (_publish/_persist/_state) remain wired via admission/digest receipts; AST inventory unchanged.

Follow-ups (lander triage, no duplicates): stale Footprint exemptions declined (only footprint_wire_schema_version/footprint_validate_overlay keyed to open sase-1p1 remain, on sase-o7); missing plans sidecar declined (existing bob-cli-dg, clean-base witnesses c22e8134/ba742b70); 27 Clippy pre-existing duplicate bob-cli-dh (witness 83b010dd, ToolRun 7bde9693); close_provenance facade change declined as stale wheel (0.43.0 executes those tests); editable wheel downgrade remains bob-cli-di (SASE_CORE_DIR used, no installer fix); obligation-loss rem

… and 904 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-df.1](bob-cli-df.1.md) | Align the protocol-1 catalog CLI count with the themes-split row | ✓ closed | small | 2026-10-27 | 1 | 1 |
| [bob-cli-df.2](bob-cli-df.2.md) | Quarantine colliding artifact-link operation IDs without blocking later writes | ✓ closed | large | 2026-10-27 | 0 | 0 |
| [bob-cli-df.3](bob-cli-df.3.md) | Keep a failed links inlet from consuming the scratch plan | ✓ closed | medium | 2026-10-27 | 0 | 0 |
| [bob-cli-df.4](bob-cli-df.4.md) | Preserve tracked and untracked edits across a failed-close relaunch reset | ✓ closed | large | 2026-10-27 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-df: Backlog batch B4: catalog count, artifact-link quarantine, propose inlet, and dirty-tree preservation [closed]"]
    n1["bob-cli-df.1: Align the protocol-1 catalog CLI count with the themes-split row [closed]"]
    n2["bob-cli-df.2: Quarantine colliding artifact-link operation IDs without blocking later writes [closed]"]
    n3["bob-cli-df.2.1: Quarantine artifact-link collisions and keep unrelated writes available [closed]"]
    n4["bob-cli-df.2.1.1: Add the Rust collision partition and quarantine contracts [closed]"]
    n5["bob-cli-df.2.1.2: Read colliding stores safely and expose quarantine in doctor [closed]"]
    n6["bob-cli-df.2.1.3: Quarantine publication replays without losing outbox payloads [closed]"]
    n7["bob-cli-df.2.1.4: Repair artifact-link durability ordering and quarantine replay [closed]"]
    n8["bob-cli-df.2.1.4.1: Repair Rust collision ordering across history and duplicate roots [closed]"]
    n9["bob-cli-df.2.1.4.2: Integrate the repaired core and finish quarantine recovery [closed]"]
    n10["bob-cli-df.2.1.4.3: Finish collision provenance and quarantine path safety [closed]"]
    n11["bob-cli-df.2.1.4.3.1: Preserve earliest history when a later identical copy descends from a competitor [closed]"]
    n12["bob-cli-df.2.1.4.3.2: Gather cross-root ancestry and finish safe quarantine recovery coverage [closed]"]
    n13["bob-cli-df.2.1.4.3.3: Repair same-payload ancestry and remaining quarantine path gaps [closed]"]
    n14["bob-cli-df.2.1.4.3.3.1: Preserve ancestral provenance across skewed identical copies [closed]"]
    n15["bob-cli-df.2.1.4.3.3.2: Pin the core repair and reject every unsafe quarantine path [closed]"]
    n16["bob-cli-df.3: Keep a failed links inlet from consuming the scratch plan [closed]"]
    n17["bob-cli-df.4: Preserve tracked and untracked edits across a failed-close relaunch reset [closed]"]
    n18["bob-cli-df.4.1: Preserve full worktrees across failed-close relaunches [closed]"]
    n19["bob-cli-df.4.1.1: Verified durable checkout snapshots [closed]"]
    n20["bob-cli-df.4.1.2: Protect reset-and-replay operations [closed]"]
    n21["bob-cli-df.4.1.3: Protect workspace preparation and cleanup fallbacks [closed]"]
    n22["bob-cli-df.4.1.4: Connect failed-close evidence and prove relaunch recovery [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n3 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n10 --> n11
    n10 --> n12
    n10 --> n13
    n13 --> n14
    n13 --> n15
    n0 --> n16
    n0 --> n17
    n17 --> n18
    n18 --> n19
    n18 --> n20
    n18 --> n21
    n18 --> n22
    n4 -.-> n5
    n5 -.-> n6
    n8 -.-> n9
    n11 -.-> n12
    n14 -.-> n15
    n19 -.-> n20
    n19 -.-> n21
    n19 -.-> n22
    n20 -.-> n22
    n21 -.-> n22
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-df.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-df.1/README.md) | [bob-cli-df.1](bob-cli-df.1.md) | 1 |
| [bbugyi200.athena.bob-cli-df.2.1.4.3.3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.4.3.3.land.md) | [bob-cli-df.2.1.4.3.3](bob-cli-df.2.1.4.3.3.md) | 1 |
| [bbugyi200.athena.bob-cli-df.2.1.4.3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-df.2.1.4.3.land/README.md) | [bob-cli-df.2.1.4.3](bob-cli-df.2.1.4.3.md) | 0 |
| [bbugyi200.athena.bob-cli-df.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.4.1.land.md) | [bob-cli-df.4.1](bob-cli-df.4.1.md) | 1 |
| [bbugyi200.athena.bob-cli-df.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.land.md) | [bob-cli-df](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`035aad5`](https://github.com/bobs-org/bob-cli/commit/035aad56c0b5819ee8ab3bb7cf718f7df72e0307) | test(catalog): align protocol entry count with themes split | [bob-cli-df.1](bob-cli-df.1.md) | 2026-10-27 21:38:58 EDT |
| bob-cli--plans | [`bob-cli--plans@4e3ffdd`](https://github.com/bobs-org/bob-cli--plans/commit/4e3ffdda70b43f850834604816ba89ab449f2906) | docs(plan): mark failed-close preservation epic and tale done | [bob-cli-df.4.1](bob-cli-df.4.1.md) | 2026-10-28 00:41:25 EDT |
| bob-cli--plans | [`bob-cli--plans@ac23ca1`](https://github.com/bobs-org/bob-cli--plans/commit/ac23ca1d38e6035d26f677706fb4118f17c74ef8) | docs(plans): mark quarantine landing plans done | [bob-cli-df.2.1.4.3.3](bob-cli-df.2.1.4.3.3.md) | 2026-10-28 10:40:37 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-db.land][1] | Check whether the catalog-count fix epic owns closing bob-cli-de | 1 |
| read-by | [agent:bob-cli-df.2.1.4.3.3.land--2][2] | Check triage witnesses | 2 |
| read-by | [agent:bob-cli-df.3][3] | Need epic decisions | 1 |
| read-by | [agent:bob-cli-dw.land][4] | Confirm closed before marking its plan done | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-db.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.4.3.3.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-df.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
