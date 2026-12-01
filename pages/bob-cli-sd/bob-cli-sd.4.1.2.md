# Bead: bob-cli-sd.4.1.2 — Implement moving-label planning and frozen MOVED records

[Bead Pages](../README.md) / [bob-cli-sd.4.1](bob-cli-sd.4.1.md) / bob-cli-sd.4.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.md) · **Assignee:** `bob-cli-sd.4.1.2` · **Size:** medium
**Created:** 2026-11-30 14:09:29 EST · **Closed:** 2026-11-30 20:41:30 EST
**Plan:** [202611/shared\_dependent\_move\_planner.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/shared_dependent_move_planner.md)

## Description

policy: implement ordered label moves with target eligibility, stay reasons, id minting, project-aware cycle checks, fan-out, per-source attribution, and MOVED records over staged snapshots.

## Notes

[2026-12-01T01:41:30Z · bob-cli-sd.4.1.2] Label-policy planner landed: MovePolicy::LABEL (Stay/Mint/record) in src/native/dependent_moves/policy.rs with TargetVerdict/StayReason/MovedRow/StayedRow/MoveTarget/StayWarning results, frozen per-source membership, per-(S,D,T) cycle checks rebuilt through merge_dependency_edges, mint-on-accept via mint_block_id, project-internal checks reusing ProjectTree/is_internal_target, fan-out with per-source attribution, and one MOVED line per source/target via format_moved_line/moved_insert_slot. Verified: 15 dependent_moves tests (eligibility, stays, mint, fan-out, attribution, absorb, CRLF), 68 task_merge tests unchanged, task_dependencies/task_status_hooks suites green, cargo fmt clean, full clippy gates clean, workspace lib 8520 + cli 4418 + all integration targets green across time-boxed runs (no failures). Merge path byte-identical (MovePolicy::MERGE arm untouched). Temporary allowances to clean when bob-cli-sd.5 wires LABEL: cfg_attr(not(test), allow(dead_code)) on CyclePolicy::Stay, MissingIdPolicy::Mint, MovePolicy::LABEL, code()s, MoveTarget/MovedRow/StayedRow/StayWarning. No memory edits; no version/changelog touches.

## Dependencies

- **Depends on:** [bob-cli-sd.4.1.1](bob-cli-sd.4.1.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.4.1.3](bob-cli-sd.4.1.3.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.4.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md) | [bob-cli-sd.4.1.2](bob-cli-sd.4.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a831177`](https://github.com/bobs-org/bob-cli/commit/a831177ce432fc75949afa3d814f3c12e70556ed) | feat(dependent-moves): implement moving-label planning and frozen MOVED records | [bob-cli-sd.4.1.2](bob-cli-sd.4.1.2.md) | 2026-11-30 20:42:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.4.1.2][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-sd.4.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.land.md

<!-- sase:referenced-by:end -->
