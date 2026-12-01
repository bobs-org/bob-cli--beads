# Bead: bob-cli-sd.5 — Capture composes moving closes before cancel and complete

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.5` · **Size:** large
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-12-01 11:30:54 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

capture: run the planner for moving closing edges before the cancel and complete writers in one staged batch, report dependents rows and copy in JSON and human output, add the capture-complete estimate, and prove the six invariants.

## Notes

[2026-12-01T16:31:24Z · bob-cli-sd.5.1.land] Phase close verification: child epic bob-cli-sd.5.1 closed with cross-note S1->S2->S3 ordering (S3 before D before retired S1/S2), final report lines (moved rows at final D line 11, idless stays distinct via ordinals), docs (capture-complete dependents_estimate, MD6/MD7/MD8 Rust implemented) and gates (relations_dependents 32 passed, dependent_moves 39, batch_move 2, dependents_estimate 4, lint/fmt clean, docs-check 449/1, sase tool run check exit 0). No remaining epic-symbols. Containing epic bob-cli-sd left to land agent; siblings 6,7,9,10 untouched.

## Dependencies

- **Blocks:** [bob-cli-sd.10](bob-cli-sd.10.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.2](bob-cli-sd.2.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.4](bob-cli-sd.4.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.6](bob-cli-sd.6.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.7](bob-cli-sd.7.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) | [bob-cli-sd.5](bob-cli-sd.5.md) | 0 |
