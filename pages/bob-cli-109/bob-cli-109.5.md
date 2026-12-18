# Bead: bob-cli-109.5 — task-status-cycler Ctrl+Enter integration

[Bead Pages](../README.md) / [bob-cli-109](README.md) / bob-cli-109.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.5` · **Size:** large
**Created:** 2026-12-16 15:56:07 EST · **Closed:** 2026-12-17 15:26:03 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

## Description

took-close: wire the card into task-status-cycler's Ctrl+Enter close (ask first, existing pipeline, then one bob capture -T settle), with mirrored eligibility vectors, capability gating, handled cancel, skipped own retirement for the handed identity, failure fallback, take-back, walk and Gap Note chaining, docs, and bob plugins sync.

## Notes

[2026-12-17T04:41:34Z · bob-cli-105.land] RELATED (bob-cli-105 landing, cross-epic heads-up): task-status-cycler Ctrl+Enter, completeTaskAtCursor, single-row Alt+] to x, counted ranges, and transcluded/Task Link closes no longer run obsidian-tasks-plugin:set-status-symbol-to-x on recurring rows. They call bob-ledger-tools api.taskRecur.commitClose (src/181-plugin-task-recur-close.js), which writes close, spawn, recipe carry, chain, closed_at, and settle as one undo; a refusal is a handled failure that must never fall through to Tasks or a local writer. The Took plan exempts recurring tasks (R1), and bob capture took.rs refuses them (TookRefusal::Recurring), so the Took card's eligibility check must run before, or stay out of, that recurring branch, and any 'existing pipeline' fallback must not re-route a recurring close through the Tasks command.

[2026-12-17T15:49:25Z · bob-cli-109.5] PROPOSED FOLLOW-UP: Restore standalone Took Gap Note offers in bob-cli (same issue as bob-cli-109.6 note 1) — at 6b290975 task_complete.rs builds already_done with took but no pomodoro_start/close/past, so gap_note.rs::gestures_from_items skips it. Test a Done-today -T record after a noteworthy gap and silent -T 0. Obsidian must use only the returned gap_note.offer.

[2026-12-17T15:54:06Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): no qualifying commit and no NO_COMMIT_REASON (agent bob-cli-109.5--plan)

[2026-12-17T20:26:45Z · bob-cli-109.5.1.land--esc_abae2c0b] Verified took_card §§5, 6.1, 6.3 and 7.5 through the five children of 109.5.1 and closeout. Eligibility vectors match bob-cli. Tests cover desktop capability and binary replacement, Mail and cancellation before writing, recurring bypass, successor ordering, scoped retirement, guarded -T including zero, failure and retry, walk and returned Gap Note ordering, and same-day take-back with edited and untouched ledgers including unnamed rows. CLI generation of standalone gap offers remains separately tracked in note 2. Plugin and hotkey docs checked. Full npm test, docs:check, local bob link tests 19/19 and vault sync verified. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-109.4](bob-cli-109.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.md) | [bob-cli-109.5](bob-cli-109.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.land][1] | Check whether the Took Ctrl+Enter phase knows recurring Ctrl+Enter now routes through api.taskRecur.commitClose | 1 |
| read-by | [agent:bob-cli-109.5.1.4][2] | Need governing epic decisions and phase context | 1 |
| read-by | [agent:bob-cli-109.5.1.5][3] | Check for coordinated fixes to missing Took block tracking before fixing the observed capture -T panic | 2 |
| read-by | [agent:bob-cli-109.5.1.land--esc_abae2c0b][4] | Check automatic phase close and verify the landing note after closing child epic | 3 |
| read-by | [agent:bob-cli-109.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md

<!-- sase:referenced-by:end -->
