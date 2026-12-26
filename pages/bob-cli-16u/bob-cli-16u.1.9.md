# Bead: bob-cli-16u.1.9 — Reach epics, closed tasks and the agent note

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.9` · **Size:** medium
**Created:** 2026-12-25 10:16:22 EST · **Closed:** 2026-12-25 16:42:21 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

reach: in sase-bob, send the same note to an open child epic, remind once when the task is done, and record sent, read, blocked and missed changes on the agent note.

## Notes

[2026-12-25T21:41:58Z · bob-cli-16u.1.9] HANDOFF for lane, quiet and prove, all in sase-bob and off unless bob_sase.live_updates.enabled is true and sase_api.live_updates_on(config) agrees (SASE must now also have sase.bead.changes.followers).
- Stage: tick.UPDATES now runs live_reach.ReachDesk, which runs live_updates.UpdateDesk first and then follows each request: done reminder, copies for an open epic, who has read what, what a returned run missed, and the facts on the agent note. ctx.updates is the ReachDesk; the UpdateDesk is ctx.updates.updates.
- Splitting stages: the follow-up needs the task readings and the sync time of CancelDesk.tasks, and the ledger lock. It asks for the sync time through ctx.cancels.ask_sync (ReachDesk.waiting).
- Vault writes: only BobClient.record_task_changes, and only when TaskChanges differs from what bob agents list says. No heartbeat, no timeline entry, no --state. An idle tick writes nothing.
- Ledger v16: live_notes.done and read_at, live_copies (note, epic, copy), live_texts.done_since, block_changed and missed (NULL until decided, then final).
- New tick counts: done_reminders, epic_notes, changes_read, changes_missed, change_facts. Status and doctor also count unread and missed; doctor warns as bob.task_changes when this bob does not know the keys.
- For prove: tests/e2e/test_live_updates.py runs the whole path against a real bob on a scratch vault (BOB_E2E_BIN). A live land agent reading the epic's note is not exercised yet.

[2026-12-25T21:42:03Z · bob-cli-16u.1.9] PROPOSED FOLLOW-UP: sase-bob check is still red on the unmodified base ad88d43 with source-built sase and sase-core — the same 97 tests fail or error there as with this phase (77 in test_harvest, 10 in test_reactions, 6 in test_macro_workflow, 2 in test_draft, 2 in test_grant_harvest). bob-cli-126, bob-cli-132 and bob-cli-11a track parts of it; the planning-swarm setup errors in test_harvest are the largest group.

[2026-12-25T21:42:09Z · bob-cli-16u.1.9] PROPOSED FOLLOW-UP: sase-bob e2e test_questions::test_a_question_closed_without_an_answer_fails_then_recovers fails in both variants on the unmodified base ad88d43 — the agent note stays running instead of failed with reason no answer, run with the installed bob 0.10.0+269 and source-built sase. The cause is not known; it may be the test's fake host verdict or harvest itself.

[2026-12-25T21:42:21Z · bob-cli-16u.1.9] sase-bob now follows each edited task to its readers, switched off by default (bob_sase.live_updates.enabled): an open child epic gets the same note once, marking the task done adds one 'Bob task marked done' note per run, SASE's delivery data says what was read, a returned run's missed changes are counted once after the first completed sync, and the agent note gets the task_changes_* facts only when one differs. Ledger v16, doctor and status counts, docs.
Verified: 44 whole-tick tests (running epic, second epic, closed epic, return with one unread change, edit after the return, a Bob without the keys, redo, accept, refusals, store trouble); store tests on real throwaway bead stores with a crash before the commit, before the push and before the ledger write, each ending with one note; 3 end-to-end tests with the installed bob 0.10.0+269 on a scratch vault, showing the facts read back equal, nothing is rewritten, and the note's timeline stays as it was; 22 planted bugs, of which 1 was equivalent code, 1 showed a needless guard that I removed, and the rest are caught.
Full sase tool run check: ruff, mypy and coverage pass (91.65%); 2981 tests pass; the 97 that fail or error are exactly those of the clean base ad88d43 (noted as a follow-up). Not exercised with a live land agent or the real vault: that is phase prove.

## Dependencies

- **Blocks:** [bob-cli-16u.1.11](bob-cli-16u.1.11.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16u.1.13](bob-cli-16u.1.13.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.6](bob-cli-16u.1.6.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.8](bob-cli-16u.1.8.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md) | [bob-cli-16u.1.9](bob-cli-16u.1.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.12][2] | Hand-off notes from vault sync signals | 1 |
| read-by | [agent:bob-cli-16u.1.13][3] | Check whether a sibling sase-bob phase changes the ledger schema or the deployed plugins | 1 |
| read-by | [agent:bob-cli-16u.1.14][4] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.6][5] | Consumer of the task-change facts | 1 |
| read-by | [agent:bob-cli-16u.1.8][6] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][7] | Confirm the close | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
