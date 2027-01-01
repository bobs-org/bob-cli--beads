# Bead: bob-cli-1bq.1.5 — One ID space, and the right gates

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.5` · **Size:** medium
**Created:** 2026-12-31 13:25:46 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

gates: in bob-cli, keep block IDs unique across the pair, teach merge, split, sync-merge and agent notes about idea notes, and refuse hand moves into one.

## Notes

[2027-01-01T08:46:52Z · bob-cli-1bq.1.5] PROPOSED FOLLOW-UP: a queued reading insert ignores IDs promised in the other note of an idea-note pair — src/native/note_queue/reading.rs picks a fallback ID around Queue::promised_ids for its own note only. It does avoid IDs already written in the partner. ref_tasks/insert.rs promised_ids already shows the fix: add the partner path promises.

[2027-01-01T08:47:09Z · bob-cli-1bq.1.5] bob-cli-1bl (known flake, task_agent_ids only_changed_agent_notes_are_opened_again) failed once in a parallel lib run of this phase and passed 4 of 4 alone; this phase does not touch that code.

## Dependencies

- **Blocks:** [bob-cli-1bq.1.10](bob-cli-1bq.1.10.md) ◐ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.5/README.md) | [bob-cli-1bq.1.5](bob-cli-1bq.1.5.md) | 0 |
