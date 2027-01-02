# Bead: bob-cli-1bq.1.5 — One ID space, and the right gates

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.5` · **Size:** medium
**Created:** 2026-12-31 13:25:46 EST · **Closed:** 2027-01-01 06:35:58 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

gates: in bob-cli, keep block IDs unique across the pair, teach merge, split, sync-merge and agent notes about idea notes, and refuse hand moves into one.

## Notes

[2027-01-01T08:46:52Z · bob-cli-1bq.1.5] PROPOSED FOLLOW-UP: a queued reading insert ignores IDs promised in the other note of an idea-note pair — src/native/note_queue/reading.rs picks a fallback ID around Queue::promised_ids for its own note only. It does avoid IDs already written in the partner. ref_tasks/insert.rs promised_ids already shows the fix: add the partner path promises.

[2027-01-01T08:47:09Z · bob-cli-1bq.1.5] bob-cli-1bl (known flake, task_agent_ids only_changed_agent_notes_are_opened_again) failed once in a parallel lib run of this phase and passed 4 of 4 alone; this phase does not touch that code.

[2027-01-01T11:35:49Z · bob-cli-1bq.1.5] PROPOSED FOLLOW-UP: capture_pomodoros_agenda::september_shaped_vault_finishes_fast is flaky under a parallel lib run — its 250 ms wall-clock limit was missed once at 297 ms in this phase gate; alone it takes about 100 ms. bob-cli-1ar.1.1 noted the same.

[2027-01-01T11:35:58Z · bob-cli-1bq.1.5] New and typed block IDs are unique across an idea-note pair (capture, completion, capture-task-id, move, split, demote, agents, readings, recurring turns, archive reservations). Merge and sync put-back accept an idea note; lanes and archive skip it; task move and ref reparent refuse it and name the owner; an agent note's parent stays on the owner. Integrated on top of 1.3 and 1.4; updated 1.4's test that let the idea note reuse an owner-only ID, and refused one draft writing one new ID into both notes. Verified: gate a4162dd4 passed before that integration. On the integrated tree the gate 4923489f passed fmt, clippy and every test target except one lib test, a 250 ms timing test that passes alone; the full lib suite then passed 11895/0 on the same source. docs-check passed. Earlier gate b9f8ed43 failed only on known flake bob-cli-1bl.

## Dependencies

- **Blocks:** [bob-cli-1bq.1.10](bob-cli-1bq.1.10.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.5/README.md) | [bob-cli-1bq.1.5](bob-cli-1bq.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ac3f165`](https://github.com/bobs-org/bob-cli/commit/ac3f16561b5994e6c2c364d1cac5088bcea83377) | feat(idea-notes): share block IDs across a pair and refuse hand moves | [bob-cli-1bq.1.5](bob-cli-1bq.1.5.md) | 2027-01-01 06:37:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | See sibling phase notes before drilling | 2 |
| read-by | [agent:bob-cli-1bq.1.5][2] | Confirm it closed | 2 |
| read-by | [agent:bob-cli-1bq.1.8][3] | Does the gates phase own ID suggestions and capture-task-id? | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
