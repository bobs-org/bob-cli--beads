# Bead: bob-cli-109.6 — Bob Mac Capture Took step

[Bead Pages](../README.md) / [bob-cli-109](README.md) / bob-cli-109.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.6` · **Size:** large
**Created:** 2026-12-16 15:56:08 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

## Description

took-mac: add the preview row, the in-panel Took step before successor offers, the past_record capability gate, and the single -T submit to bob-mac-capture, with protocol docs, a preview-lane bench, and the exact-SHA macOS CI run watched to green.

## Notes

[2026-12-17T15:04:00Z · bob-cli-109.6] PROPOSED FOLLOW-UP: Restore Gap Note offers after a standalone Took record — at bob-cli 6b290975, src/native/capture/task_complete.rs sets took and leaves pomodoro_start, pomodoro_close and pomodoro_past empty. Those are the only fields gap_note.rs::gestures_from_items reads, so offer_from_batch exits before checking the bracketed gap. Cover an eligible -T record after a noteworthy gap and ensure -T 0 stays silent per the parent design §§5.4 and 6.2.

[2026-12-17T15:05:47Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): no qualifying commit and no NO_COMMIT_REASON (agent bob-cli-109.6--plan)

[2026-12-18T03:18:15Z · bob-cli-109.6.1.land] PROPOSED FOLLOW-UP: Mac timing exception relayed from bob-cli-109.6.1.1 #2 and bob-cli-109.6.1.4 #1. No live Mac session was available. Track paired eligible and control preview-settled p50/p95 on bob-cli-10r. The 24h unpaired n=4 sample is not acceptance. The NO COMMIT (unexplained) from the planning agent in #2 is accounted for by plan:202612/mac_took_step.md, its four completed implementation phases and the linked Mac commits starting at 98cc6e06. Landing is pending the mixed-close correction.

## Dependencies

- **Depends on:** [bob-cli-109.3](bob-cli-109.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.md) | [bob-cli-109.6](bob-cli-109.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.6.1.4--2][1] | Verify existing notes, parent context, and bob-cli-10o pre-existing test failure tracking before closing bob-cli-109.6.1.4 | 1 |
| read-by | [agent:bob-cli-109.6.1.land][2] | Check the containing phase acceptance criteria and previous notes | 1 |
| read-by | [agent:bob-cli-109.6.1.land--1][2] | Inspect epic, phase, and known CI issues after macos-ci-check failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md

<!-- sase:referenced-by:end -->
