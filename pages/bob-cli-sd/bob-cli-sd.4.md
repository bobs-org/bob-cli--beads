# Bead: bob-cli-sd.4 — Shared dependent-move planner extracted from task merge

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.4` · **Size:** large
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-12-01 06:57:14 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

planner: extract merge's dependent re-pointer into src/native/dependent_moves with cycle and missing-id policy knobs, add stay-and-free fates, target eligibility, fan-out, and MOVED records; keep bob task merge byte-identical; pass rule vectors.

## Notes

[2026-12-01T03:09:13Z · bob-cli-sd.4.1.land] LANDING HANDOFF: bob-cli-sd.4.1 review found epic-owned occurrence-reporting, absorption inverse-mirror, and canonical-indent gaps, now covered by a medium repair tale that must close the child and this phase when verified. Capture remains bob-cli-sd.5. The remaining documented cfg_attr(not(test), allow(dead_code)) allowances in src/native/dependent_moves/types.rs are CyclePolicy::Stay, MissingIdPolicy::Mint, MovePolicy::LABEL, TargetVerdict::code, StayReason::code, and MoveTarget/MovedRow/StayedRow/StayWarning. Remove those when bob-cli-sd.5 adds its first production LABEL caller. No --epic-symbol entries belong to this phase or bob-cli-sd.4.1. No child proposed unrelated follow-up work.

[2026-12-01T11:57:37Z · bob-cli-sd.4.1.land] PHASE VERIFICATION (bob-cli-sd.4.1 land): Closed by delegated-work cascade when bob-cli-sd.4.1 closed. Verified the phase scope is met: src/native/dependent_moves holds the pure engine (staged snapshots plus NoteIndex, no disk/config/clock reads) with CyclePolicy/MissingIdPolicy knobs, stay fates and reasons, target eligibility, fan-out with per-source attribution, frozen MOVED records, LABEL-only inverse-mirror retirement, canonical slot indent. bob task merge is byte-identical (MERGE arm, MG21 timing, dependent_move_extract fixture unchanged since 72661824). All 23 rule vectors pass. just check passed (ToolRun 678c3fdac655d170fb79cceb5148072a). HANDOFF to bob-cli-sd.5 (unchanged): when capture adds the first production LABEL caller, remove the cfg_attr(not(test), allow(dead_code)) allowances in src/native/dependent_moves/types.rs on CyclePolicy::Stay, MissingIdPolicy::Mint, MovePolicy::LABEL, TargetVerdict::code, StayReason::code, and MoveTarget/MovedRow/StayedRow/StayWarning. No --epic-symbol entries for this phase or bob-cli-sd.4.1. Containing epic bob-cli-sd left to its land agent.

## Dependencies

- **Depends on:** [bob-cli-sd.3](bob-cli-sd.3.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.5](bob-cli-sd.5.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.md) | [bob-cli-sd.4](bob-cli-sd.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.4.1.2][1] | Need parent phase governing decisions | 1 |
| read-by | [agent:bob-cli-sd.4.1.land][2] | Need parent phase scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.land.md

<!-- sase:referenced-by:end -->
