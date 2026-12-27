# Bead: bob-cli-18s.1.3 — bob templates add

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.3` · **Size:** medium
**Created:** 2026-12-27 09:11:42 EST · **Closed:** 2026-12-27 14:16:38 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

## Description

add: capture only the missing tasks in one write, make a second press harmless, and finish the catalog, completion, docs and host probe.

## Notes

[2026-12-27T19:15:59Z · bob-cli-18s.1.3] PROPOSED FOLLOW-UP: `bob templates check` does not report an unfinished `TODO:` in an agent task — `bob templates add` refuses such a template with code `agent_todo_confirmation_required` and writes nothing, but `check` calls the same template fine, so the problem only shows when the template is used. `check` could report it as a problem of the template.

[2026-12-27T19:16:11Z · bob-cli-18s.1.3] For the Obsidian phases, `bob templates add ID -f json` prints: ok, schema_version 1, today, warnings[], dry_run, template{id,name,key,agents}, added[], existing[], dropped_links[{title,block_id,link,to{title,block_id,state}}], open{path,block_id}|null. Rows of added and existing have the fields of the tasks in `list`. Nothing to add is ok:true with added empty and open set. A refusal exits 1 with a code and writes nothing: note_changed, lock_busy, io_error, capture_failed, or the code of capture itself (agent_request_refused, agent_todo_confirmation_required). Reference: docs/task-templates.md.

[2026-12-27T19:16:38Z · bob-cli-18s.1.3] bob templates add works as planned: it captures only the missing tasks, in one write, through the capture planner in process. Tests cover pressing twice, 4 presses at once, day then week, week then day, week on a Tuesday, a closed, canceled and archived task, a missing daily note, a note edited during the write (planned once more), a write that fails halfway, an agent run refused, and a draft with no route with and without -i. Each case leaves one task per ID, and a failed add leaves every file unchanged. Catalog row, completion of template IDs, docs and the task-templates probe in bob-host-currency are in. Verified on the final tree: sase tool run check (run 5453e064f7ce4aa79fa05d1039d1daae: fmt, clippy, 7061 tests passed, 0 failed), just docs-check and just check-scripts all exit 0. The probe was tried only against local old and new builds, not against the machines over SSH, and add was tried only on scratch vaults.

## Dependencies

- **Depends on:** [bob-cli-18s.1.2](bob-cli-18s.1.2.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18s.1.5](bob-cli-18s.1.5.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.3/README.md) | [bob-cli-18s.1.3](bob-cli-18s.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`98ba6d5`](https://github.com/bobs-org/bob-cli/commit/98ba6d52bc9b03077de2211359ae2bb1723f9720) | feat(templates): add bob templates add | [bob-cli-18s.1.3](bob-cli-18s.1.3.md) | 2026-12-27 14:18:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.3][1] | Confirm the close | 3 |
| read-by | [agent:bob-cli-18s.1.5][2] | Dependency phase: what templates add landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.5/README.md

<!-- sase:referenced-by:end -->
