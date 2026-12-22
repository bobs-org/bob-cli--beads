# Bead: bob-cli-11x.8.1.4 — Settle individual project links, offers and previews

[Bead Pages](../README.md) / [bob-cli-11x.8.1](bob-cli-11x.8.1.md) / bob-cli-11x.8.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) · **Assignee:** `bob-cli-11x.8.1.4` · **Size:** medium
**Created:** 2026-12-21 18:48:30 EST · **Closed:** 2026-12-22 01:30:50 EST
**Plan:** [202612/project\_bullet\_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)

## Description

links: Integrate resident edges with colon links, both project forms, moves, promotion, selection and final reporting. Test mixed outcomes and prepare the guarded dependency path for the picker rollout.

## Notes

[2026-12-22T06:30:04Z · bob-cli-11x.8.1.4] HANDOVER for relations and picker: src/native/capture/row_links.rs owns a new project's held links. Before the note is rendered, HeldLinks::find works out which rows and moves the draft leaves blocked. They render as named Ready tasks and get no link and no offer, so nothing is linked and then unlinked. After Pass 2, settle_held_links raises their open prerequisites (never a ^prj) and writes the guards from one shared graph, or from the draft's own notes when no vault task is involved. refresh_project_links rereads task_links and moved rows from the final staged text, late in plan_capture_batch_inner. A relation has to be written before that call if it changes a row's line. New additive JSON: project_note.task_link_guards[] = {block_id, reasons, promoted, detail}, omitted when empty; a project blocked as a whole keeps the item's link_guard. Human preview: one stop line per held task under the project. The gate refuse_unwired_row_relationships is still in place, so no CLI test covers the new JSON or human lines yet; I checked them by hand on a scratch build without the gate. Add those CLI tests when the gate goes. Relations on rows are still dropped. The ^prj promotion follow-up noted on bob-cli-11x.8.1.3 is fixed here.

[2026-12-22T06:30:12Z · bob-cli-11x.8.1.4] PROPOSED FOLLOW-UP: a new project under an already-blocked parent drops its :id links silently — when ^prj inherits its block and the draft has no relationships, :id tasks stay unlinked but neither link_guard nor the preview says so. Same on the base commit; left alone here.

[2026-12-22T06:30:44Z · bob-cli-11x.8.1.4] Exact trigger for the PROPOSED FOLLOW-UP above: the parent ^prj carries #prj_is_blocked (or a future schedule). Draft `Plan trip @work^trip@` with `- Pack bags :pack`: the base and new release binaries both print the ^prj as [?], write no link, and report task_links [], no link_guard and no message.

[2026-12-22T06:30:50Z · bob-cli-11x.8.1.4] A new project's tasks are now linked, offered or held one by one, in both project forms and for moved tasks. A task the draft leaves blocked keeps its ID and prerequisites, gets no Task Link, offer or Pomodoro, and its open prerequisites rise to Next (never a ^prj); siblings are linked as usual. JSON adds project_note.task_link_guards[]; task_links lists only links in the final day note.
Verified on my tree: just lint, fmt check, doctests and just docs-check pass; 10740 lib tests, 5369 CLI tests and all other test binaries pass. Merged onto origin/master f79ac433e in a scratch clone: 10747 lib and 5375 CLI tests pass. After the first run only the position of one line in a unit test changed, to match the same fix upstream. 17 planner tests cover a blocked and a linked task together, no orphan Pomodoro, a later star, a blocked project, -p with duplicate titles, a move between siblings, and dry run versus commit. Drafts that work today are level with base in time and JSON; pure newborn chains still build no vault graph.
Not covered by CLI tests: the new JSON and human guard lines, because the public refusal stays until relations and the picker land. I checked those by hand on a scratch build without the refusal.

## Dependencies

- **Depends on:** [bob-cli-11x.8.1.3](bob-cli-11x.8.1.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.8.1.5](bob-cli-11x.8.1.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.8.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.4/README.md) | [bob-cli-11x.8.1.4](bob-cli-11x.8.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d160f5b`](https://github.com/bobs-org/bob-cli/commit/d160f5b6914fc8b73d288a4c9b593a07ce520031) | feat(capture): settle links and offers of project task rows | [bob-cli-11x.8.1.4](bob-cli-11x.8.1.4.md) | 2026-12-22 01:32:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.8.1.3][1] | Need the boundary with the next phase | 1 |
| read-by | [agent:bob-cli-11x.8.1.4][2] | Confirm the close | 3 |
| read-by | [agent:bob-cli-11x.8.1.5][3] | Check the previous phase's handover notes before writing tests | 2 |
| read-by | [agent:bob-cli-11x.8.1.6][4] | See which follow-ups the sibling already recorded | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md

<!-- sase:referenced-by:end -->
