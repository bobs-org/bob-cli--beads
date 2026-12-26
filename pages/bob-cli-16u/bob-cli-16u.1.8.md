# Bead: bob-cli-16u.1.8 — Keep the bead's task text current

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.8` · **Size:** medium
**Created:** 2026-12-25 10:16:21 EST · **Closed:** 2026-12-25 16:01:05 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

live: in sase-bob, replace the bead's bob_task text and add one bridge note when a task's text has settled, with the dispatch privacy checks repeated before every write.

## Notes

[2026-12-25T21:00:47Z · bob-cli-16u.1.8] HANDOFF for reach (bob-cli-16u.1.9), all in sase-bob and off unless bob_sase.live_updates.enabled is true and the installed SASE knows `mutable` (sase_api.live_updates_on(config)).
- Stage: tick.UPDATES, right after CANCELS. live_updates.UpdateDesk reuses CancelDesk.tasks (TaskReads) for the task readings and the sync time.
- Ledger v15. live_text(request_id) has updates and updated_at (what was sent), watch_digest, watch_since and unsent_since (what waits), reason and reason_since (why it was refused), and writing_digest (a write that is not known to be published). live_notes(request_id) has (note_id, sent_at), oldest first. note_id is the ID of the bead note (issue.notes[-1].id), which SASE also uses as the change ID.
- live_updates.Reason uses exactly the codes that bob-cli lists for task_changes_reason, so it can be passed on as it is.
- sase_api.update_task_in_store writes text, title and note in one commit: the note has origin bridge, the text has host. Before a launch there is no reminding note, and new files sit on a host note (NEW_FILES_LEAD).
- Done tasks are not special here: marking one done sends no text and no reminder. Requests in a terminal state are not followed, and a bead that is closed or has a return record gets nothing.
- A move under a private note is recorded as private_note at once, even without an edit.

[2026-12-25T21:00:53Z · bob-cli-16u.1.8] PROPOSED FOLLOW-UP: sase-bob check is red on the unmodified base affac28 with source-built sase and sase-core — 97 tests fail or error there exactly as they do with this phase: 77 in test_harvest, 10 in test_reactions, 6 in test_macro_workflow, 2 in test_draft, 2 in test_grant_harvest. bob-cli-126, bob-cli-132 and bob-cli-11a track parts of it; the planning-swarm setup errors in test_harvest are the largest group.

[2026-12-25T21:01:05Z · bob-cli-16u.1.8] sase-bob keeps a bead's task text current, switched off by default (bob_sase.live_updates.enabled). New stage updates after cancels, ledger v15, checks before every write, one commit per update, doctor check and status facts, docs. Verified: 62 whole-tick tests, and 12 tests on real throwaway bead stores, incl. a crash after the note, before the commit, between commit and push, and before the ledger write, each ending with one note and one commit. Full sase tool run check: ruff, mypy and coverage pass (91.58%); 2920 tests pass; the 97 that fail or error do so identically on clean base affac28 (noted as a follow-up). Not exercised with a live agent or the real vault: that is phase prove.

## Dependencies

- **Depends on:** [bob-cli-16u.1.1](bob-cli-16u.1.1.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.4](bob-cli-16u.1.4.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.7](bob-cli-16u.1.7.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16u.1.9](bob-cli-16u.1.9.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md) | [bob-cli-16u.1.8](bob-cli-16u.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.13][2] | Check whether a sibling sase-bob phase changes the ledger schema or the deployed plugins | 1 |
| read-by | [agent:bob-cli-16u.1.14][3] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.8][4] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16u.1.9][5] | Sibling phase notes that this phase builds on | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
