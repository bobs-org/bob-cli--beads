# Bead: bob-cli-s8.3.1.2 — Link existing tasks into past recordings and stamp their clock

[Bead Pages](../README.md) / [bob-cli-s8.3.1](bob-cli-s8.3.1.md) / bob-cli-s8.3.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-s8.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.3.md) · **Assignee:** `bob-cli-s8.3.1.2` · **Size:** medium
**Created:** 2026-11-30 06:42:08 EST · **Closed:** 2026-11-30 09:02:36 EST
**Plan:** [202611/clock\_pin\_fills.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/clock_pin_fills.md)

## Description

linked-past-recording: add an all-link parent-line tail to x= items, resolve and attach those tasks to the selected recording in the existing transaction, reuse close outcomes and counted-link clock stamping, and expose the clock in preview and result.

## Notes

[2026-11-30T14:01:49Z · bob-cli-s8.3.1.2] PROPOSED FOLLOW-UP: Address the meetings URL date time-bomb tracked by bob-cli-s7 — row_badge_decodes_without_a_journal_entry fails on 2026-11-30 at the real-clock seven-day boundary with NoMeeting; reproduced in isolation, and earlier bob-cli-s8.1/bob-cli-s8.3.1.1 notes confirm the identical clean-base failure.

[2026-11-30T14:02:36Z · bob-cli-s8.3.1.2] Implemented parent-line all-link tails, parser/editor spans and JSON, explicit-row transactional attachment, close outcomes, and Worked/off-clock stamps. Verified focused parser and CLI tests, cargo fmt, docs-gen, docs-check, and just check: all gates passed except the existing bob-cli-s7 meetings date time-bomb (8,395 lib tests passed, 1 failed; earlier phases confirmed the identical failure on clean base). No --epic-symbol entries remained.

## Dependencies

- **Depends on:** [bob-cli-s8.3.1.1](bob-cli-s8.3.1.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.3.1.3](bob-cli-s8.3.1.3.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.3.1.2/README.md) | [bob-cli-s8.3.1.2](bob-cli-s8.3.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5f053ae`](https://github.com/bobs-org/bob-cli/commit/5f053ae034bb275c3009ec97e35a6df5a457e050) | feat(capture): link tasks to past recordings | [bob-cli-s8.3.1.2](bob-cli-s8.3.1.2.md) | 2026-11-30 09:04:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.3.1.2][1] | Need the phase scope, prior notes, and design file before continuing assigned work | 3 |
| read-by | [agent:bob-cli-s8.3.1.3][2] | Check phase notes for prior work and sibling state | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.3.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.3.1.3/README.md

<!-- sase:referenced-by:end -->
