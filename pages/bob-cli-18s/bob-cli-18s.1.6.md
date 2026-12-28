# Bead: bob-cli-18s.1.6 — The task chip

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.6` · **Size:** medium
**Created:** 2026-12-27 09:11:43 EST · **Closed:** 2026-12-27 18:17:31 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

## Description

chip: draw add: spans as pink chips that know whether their tasks exist, and add or open those tasks with ⌘↵ or a click.

## Notes

[2026-12-27T22:58:22Z · bob-cli-18s.1.6] PROPOSED FOLLOW-UP: The task-tag parity test hit its 300 s Cargo timeout — npm test and the unchanged bob-plugins 9af38ab9 export both failed at scripts/test-ledger-tools-task-tags.cjs:180 with spawnSync cargo ETIMEDOUT while the Rust build lock was held. Already tracked by bob-cli-10f, with the separate fixture mismatch tracked by bob-cli-18x.

[2026-12-27T22:58:41Z · bob-cli-18s.1.6] PROPOSED FOLLOW-UP: Full plugin suite missed three timing budgets under load — api.taskLinks open 51.55 ms and typing p95 20.99 ms (bob-cli-pg), synthetic editor typing 13.09 ms then cursor 7.00 ms (bob-cli-w5). All passed in isolation on both this change (34.51, 10.00, 11.62, 6.29 ms) and 9af38ab9 (32.31, 10.00, 11.68, 6.10 ms). No chip performance test failed.

[2026-12-27T23:02:02Z · bob-cli-18s.1.6] HANDOFF for author: Bob Chips 0.18.0 uses kind "add" with the template ID in chip.text. Existing chips already edit via Alt+Click and Mod+Shift+Y, preserving ID and label. src/082-author-modal.js only shows the Add option for an existing task chip. Offer it for all chips, complete template IDs, block unknown IDs on Save and show the task list. src/089b-add-chip.js owns the chip model, tooltip and paint. scripts/obsidian-task-chips-e2e.cjs is a real scratch Obsidian fixture with --out screenshots and a clock shim. Only generated inventory was updated, leaving author docs, visual review and memory to the author phase.

[2026-12-27T23:17:31Z · bob-cli-18s.1.6] Implemented and deployed Bob Chips 0.18.0. Verified 333 focused tests, plugin build and validation, docs:check, and the full sase tool run check. Linux scratch Obsidian passed the task chip and Ctrl+T suites, including one add on repeated activation, immediate checkmark and open, source and link targeting, blocked and finished chores, simulated midnight and older Bob, and no processes when scrolling 50 chips. Sync verified all three files unchanged after deploy. Full plugin suite had a clean-base Cargo timeout and three timing misses that passed in isolation on both revisions, recorded in the follow-up notes. No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-18s.1.5](bob-cli-18s.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18s.1.7](bob-cli-18s.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.6/README.md) | [bob-cli-18s.1.6](bob-cli-18s.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@eb5705d`](https://github.com/bobs-org/bob-plugins/commit/eb5705d019f84b6303ef6bd01434506bd9d0b3a8) | feat(bob-chips): add or open template tasks from inline chips | [bob-cli-18s.1.6](bob-cli-18s.1.6.md) | 2026-12-27 18:18:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.5][1] | Next phase depends on this one; check the boundary | 1 |
| read-by | [agent:bob-cli-18s.1.6][2] | Confirm the final phase requirements and recorded verification notes before closing | 2 |
| read-by | [agent:bob-cli-18s.1.7][3] | Find the landed chip implementation and scratch Obsidian verification setup | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.7/README.md

<!-- sase:referenced-by:end -->
