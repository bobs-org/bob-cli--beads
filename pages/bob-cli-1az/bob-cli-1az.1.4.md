# Bead: bob-cli-1az.1.4 — Answer Card that paints at once and can decline

[Bead Pages](../README.md) / [bob-cli-1az.1](bob-cli-1az.1.md) / bob-cli-1az.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.4` · **Size:** medium
**Created:** 2026-12-30 14:44:47 EST · **Closed:** 2026-12-31 05:52:10 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

## Description

card: show the answer immediately, drop the second dry run, add the no-record key and publish api.answers v3.

## Notes

[2026-12-31T10:51:53Z · bob-cli-1az.1.4] For the close phase: open the card with { text, line, decline: true, leaveNote: true }. Save filing.idEdit before finish when it is there, make the returned noteEdit, then call answers.applied(filing). Pass { fresh: true } to finish to plan a stale declined edit again. No gesture passes these options yet, so docs/question-tasks.md does not mention Ctrl+D; add it to the keys table and the closing rules there. The new host-currency markers are also still to do.

[2026-12-31T10:52:02Z · bob-cli-1az.1.4] PROPOSED FOLLOW-UP: bob-plugins unit test "the fallback fixture matches bob-cli output for the three-reserved config" (scripts/test-ledger-tools-task-tags.cjs) fails on clean master — the fixture still says "Ask Bob to hand this task to a SASE agent", bob now says "Hand to a SASE agent · links it into today". Refresh the fixture.

[2026-12-31T10:52:10Z · bob-cli-1az.1.4] Answer Card v3 in bob-plugins: the answer shows at once, one dry run for an unchanged card, Ctrl+D closes without a record for callers that opt in, api.answers v3, and the muted no-record mark in both views. Verified: the Answer Card e2e in real Obsidian passes with a debug bob built at 6af63c33e (answer on screen p50 45 ms, slowest 49 ms of 10 run alone; 58 ms p50 while the whole unit suite ran beside it), with screenshots in light, dark, forced colors and 480 px. The unchanged question-close e2e passes with today's cycler, the anatomy question e2e passes, and a bob without decline says to update and changes nothing. Unit tests: 15815 pass, 1 fails the same way on clean master (noted). Perf: 74 pass; one block-id-prompt keystroke budget failed under host load and passed alone (11.29 of 12 ms). validate and docs:check pass. Synced to the vault.

## Dependencies

- **Depends on:** [bob-cli-1az.1.2](bob-cli-1az.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1az.1.5](bob-cli-1az.1.5.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.4/README.md) | [bob-cli-1az.1.4](bob-cli-1az.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@77d99f1`](https://github.com/bobs-org/bob-plugins/commit/77d99f1c6a6e50b60444100620c6b13c8f3e0366) | feat(ledger-tools): show the answer at once and close without a record | [bob-cli-1az.1.4](bob-cli-1az.1.4.md) | 2026-12-31 05:52:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-1az.1.7][2] | Check card phase plugin marker | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
