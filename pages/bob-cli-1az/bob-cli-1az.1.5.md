# Bead: bob-cli-1az.1.5 — Obsidian writes the note, so the close stops waiting

[Bead Pages](../README.md) / [bob-cli-1az.1](bob-cli-1az.1.md) / bob-cli-1az.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.5` · **Size:** medium
**Created:** 2026-12-30 14:44:47 EST · **Closed:** 2026-12-31 07:24:17 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

## Description

close: apply bob's note edit in the editor, carry a declined record through every closing gesture, and time it in real Obsidian.

## Notes

[2026-12-31T12:06:54Z · bob-cli-1az.1.5] Work is finished in bob-plugins but not synced or landed: on 2026-12-31 07:10 athena, apollo and hypnos still run bob 0.10.0+381.ge013df2, which fails the question-decline probe. Waiting for the host builds through a monitor, as the plan says.

Verified: question-close e2e (record and no-record parts) and Answer Card e2e all pass with a bob built at 6af63c33e; npm run test:perf 75/75, validate, build:check and docs:check pass; test:unit 15,828 pass, 1 fails: "the fallback fixture matches bob-cli output for the three-reserved config" (test-ledger-tools-task-tags.cjs), which also fails on clean master.

Last key to Done, 10,000 notes, 8 runs each, p50 / p95 ms, host load 24 (after) and 26 (before):
- Enter at once: 932 / 1180 before, 728 / 935 after (bob 501 / 731)
- Enter after reading: 620 / 921 before, 508 / 1149 after (bob 282 / 625)
- Enter, then Took: 1615 / 1819 before, 1114 / 1265 after
- Ctrl+D at once: 307 / 498; after reading: 477 / 740; then Took: 778 / 944
- Answer on screen: 425-509 / 589-799 before, 23-37 / 34-86 after

Missed: Ctrl+D p95 150 ms and Enter = filing + 50 ms (Obsidian's part is about 200 ms at p50); answer on screen meets 50 ms at p50, not always at p95. Traces of a Ctrl+D close: bob 70-80 ms, two editor edits 40 ms, save and read back 50 ms, up to 50 ms until the frame is drawn (software rendering). With Took, its two capture -d runs take most of the time. Every guard was kept. The load from other agents makes these numbers noisy; the prove phase times a quiet Mac.

[2026-12-31T12:24:09Z · bob-cli-1az.1.5--1] PROPOSED FOLLOW-UP: bob-plugins test:unit fails on clean master: "the fallback fixture matches bob-cli output for the three-reserved config" (scripts/test-ledger-tools-task-tags.cjs) — the committed fixture no longer matches what bob-cli prints; not caused by this phase.

[2026-12-31T12:24:17Z · bob-cli-1az.1.5--1] Obsidian now writes bob's note edit in the open editor, and every closing gesture can close with or without a record. Synced to athena's vault; the note-edit-v1 and question-close-v1 markers are current there. apollo and hypnos have a bob that passes question-decline but not these plugin builds yet, so the rollout phase must check them. Verified on 2026-12-31 with the installed bob 0.10.0+391.g896af0d: question-close e2e record and no-record parts pass, the three close/Answer Card unit files pass 77/77, and build:check passes. Answer Card e2e, perf, validate and docs:check passed earlier on the same source. The full unit suite has one failure, which is also on clean master (see the follow-up note). Timing targets missed on a loaded host: Ctrl+D p95 150 ms, and Enter = filing + 50 ms; numbers are in note 1. The bob-plugins commit is submitted with this turn.

## Dependencies

- **Depends on:** [bob-cli-1az.1.4](bob-cli-1az.1.4.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1az.1.7](bob-cli-1az.1.7.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.1.5.md) | [bob-cli-1az.1.5](bob-cli-1az.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@dca065f`](https://github.com/bobs-org/bob-plugins/commit/dca065f1547492fafa4c8ca2445a64a241f70cb5) | feat(questions): close a question from the open editor, with or without a record | [bob-cli-1az.1.5](bob-cli-1az.1.5.md) | 2026-12-31 07:24:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.5--1][1] | Resume the phase: check status and latest notes | 1 |
| read-by | [agent:bob-cli-1az.1.7][2] | Check prior phase 5 notes and outputs | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.1.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
