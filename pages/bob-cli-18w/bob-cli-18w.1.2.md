# Bead: bob-cli-18w.1.2 — The same rules in Obsidian, with link repair

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.2` · **Size:** medium
**Created:** 2026-12-27 13:49:16 EST · **Closed:** 2026-12-27 16:04:48 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

safe-plugins: port the split and recurrence fixes to the JavaScript twins, make a cross-note Ctrl+Shift+T repair links in every note, and repair links to nested rows when a task is promoted to a project.

## Notes

[2026-12-27T21:00:37Z · bob-cli-18w.1.2] PROPOSED FOLLOW-UP: Plugin link repair skips links that spell a block ID in another case — splitting a row ending in ^QA into another note repairs [[20261103#^QA]] but leaves [[20261103#^qa]] pointing at the old note, though Obsidian opens both. Reproduced with planSplitBullets in bob-plugins. Same gap as the bob-cli-18w.1.1 follow-up for bob task move; rewriteTaskMoveBlockLinks (250-task-move.js) and the promotion backlink lookup (120-project-notes.js) match exact spelling. Fix both languages together with one shared vector.

[2026-12-27T21:00:48Z · bob-cli-18w.1.2] PROPOSED FOLLOW-UP: Closing a recurring task that is last in a note with no final newline may glue two rows in bob-cli — the plugin twin wrote "[ ] Two  - LINKS: recurred from" on one line; I fixed the twin here with its own test. src/native/task_recur/spawn.rs builds the copy the same way (moved rows are concatenated as they stand), so it probably does it too. That is from reading the Rust code, not from running it. Add a shared spawn vector with the fix.

[2026-12-27T21:00:56Z · bob-cli-18w.1.2] PROPOSED FOLLOW-UP: A plugin move or split that rewrites a link inside a daily or period note summary leaves summary_digest stale — bob-cli recomputes it (carry_rewrite_digests in src/native/task_move/plan.rs), and nothing in bob-navigation-hotkeys src mentions summary_digest. Found by reading both sides, not reproduced; an untouched draft would then look hand-edited.

[2026-12-27T21:01:02Z · bob-cli-18w.1.2] For triage of the first bob-cli-18w.1.1 follow-up (split from a note with no final newline glues the last row to the next heading): the bob-plugins split twin does not have it. I ran planSplitBullets on that shape and the heading stayed on its own line, so the fix is Rust only, plus a vector. The one failing bob-plugins unit test (test-ledger-tools-task-tags.cjs, stale #agent description) also fails on the clean base and is tracked as bob-cli-18x.

[2026-12-27T21:04:48Z · bob-cli-18w.1.2] The plugins now follow the bob-cli rules. Split and carry (Ctrl+Shift+T) rename an ID that is taken in the other note, refuse a repeated one, and repair links in every note, inside the same guarded write and Undo. Promoting a task to a project points links at every nested row, not only ^prj; reversing brings them back, checked by a round-trip test. The recurrence twin drops note IDs from the reset copy and keeps rows on their own lines. I also fixed two older bugs in that twin: a heading right after a recurring task was pulled into the new copy, and rows were glued in a note with no final newline. And Undo of a close with a carry no longer blanks a note the card had not read. Verified in bob-plugins: unit suite 874 files, one failure that also fails on the clean base (bob-cli-18x); perf suite 75/75; build:check and validate pass; bob-cli just docs-check passes with both repos. Deployed with bob plugins sync, no force: nav 2.146.1, ledger-tools 1.229.1, cycler 1.76.1. Not run: a real-Obsidian e2e, which is the round-trip phase's job.

## Dependencies

- **Depends on:** [bob-cli-18w.1.1](bob-cli-18w.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.5](bob-cli-18w.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.8](bob-cli-18w.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.2/README.md) | [bob-cli-18w.1.2](bob-cli-18w.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5211017`](https://github.com/bobs-org/bob-cli/commit/5211017bda971308abe2fee78ad95fc393a0ad47) | docs(projects): say where links go when a task becomes a project | [bob-cli-18w.1.2](bob-cli-18w.1.2.md) | 2026-12-27 16:06:37 EST |
| bob-plugins | [`bob-plugins@a5cd5c4`](https://github.com/bobs-org/bob-plugins/commit/a5cd5c4f1a7fbe22b7a4d73922f43ef5c6374536) | fix(navigation): keep links on their row when tasks split, repeat, or become projects | [bob-cli-18w.1.2](bob-cli-18w.1.2.md) | 2026-12-27 16:07:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.2][1] | Check for notes or changes before closing | 3 |
| read-by | [agent:bob-cli-18w.1.6][2] | See follow-ups already recorded so I don't repeat one | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.6/README.md

<!-- sase:referenced-by:end -->
