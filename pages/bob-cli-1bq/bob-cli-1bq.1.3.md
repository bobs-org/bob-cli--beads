# Bead: bob-cli-1bq.1.3 — Project blocking reaches the idea note

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.3` · **Size:** medium
**Created:** 2026-12-31 13:25:45 EST · **Closed:** 2027-01-01 05:08:16 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

blocking: in bob-cli, treat tasks in a project's idea note as residents for blocking, unblocking, close recovery, and successor offers.

## Notes

[2027-01-01T10:07:45Z · bob-cli-1bq.1.3] For bob-cli-1bq.1.7 (project cancel, reopen, counts). These still read one note only: the empty-project rule and pull-in trigger (a) for a close inside an idea note (task_complete/project_pull_in.rs); the cancel cascade (project_cancel/cascade.rs) and pending_cascade_hold_indexes; project_resident_paths (task_cancel/recovery.rs, also used by capture/offer_verdicts.rs); and project_cancel/restore.rs, which builds contexts with for_note_after_lifecycle. Shared view to use: ProjectContext::for_notes, blocking_open_ids, resident_files, ProjectTree::residents. In capture, idea_pairs::add_partners loads the other note of a pair.

[2027-01-01T10:07:52Z · bob-cli-1bq.1.3] Known limit: capture goes from ^prj to its idea note by the owner's idea_note: key and never scans. In a one-way pair without that key, '@owner+prj &x' leaves parked tasks unblocked until the next reconcile, which follows parent:. docs/idea-notes.md says so.

[2027-01-01T10:08:00Z · bob-cli-1bq.1.3] PROPOSED FOLLOW-UP: The & picker lets ^prj pick its own tasks — 'capture-complete' for '@sase+prj &' offers residents of the project's own note and idea note as insertable, though capture then refuses them. The own-note half predates this phase. The * picker already disables them.

[2027-01-01T10:08:16Z · bob-cli-1bq.1.3] Tasks in a project's idea note are now residents for reconcile, capture checks, link guard, close recovery, successor and keep-moving offers; ^prj never waits on its own parked task. Verified on top of bob-cli-1bq.1.4 (bef91be7e): sase tool run check passed (run 90a40611af57447c46e1ef13aa00b988); library suite 11887 passed, CLI suite 6286 passed. New: 6 CLI tests in tests/cli/idea_notes_blocking.rs and 3 unit tests. Docs gates passed, tutorial and a final strict docs build included. Not measured: capture speed; vaults without idea notes pay one extra substring search per scanned note.

## Dependencies

- **Depends on:** [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.7](bob-cli-1bq.1.7.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.3/README.md) | [bob-cli-1bq.1.3](bob-cli-1bq.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a657844`](https://github.com/bobs-org/bob-cli/commit/a65784419ccada072e4f8722dda375606a57d90e) | feat(tasks): block and recover parked tasks with their project | [bob-cli-1bq.1.3](bob-cli-1bq.1.3.md) | 2027-01-01 05:09:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | See sibling phase notes before drilling | 1 |
| read-by | [agent:bob-cli-1bq.1.3][2] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-1bq.1.6][3] | Check blocking phase notes; plugin result must match it | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
