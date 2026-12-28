# Bead: bob-cli-18w.1.8 — Ctrl+Shift+T brings a task back

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.8` · **Size:** medium
**Created:** 2026-12-27 13:49:18 EST · **Closed:** 2026-12-27 20:04:02 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

bring-back: open a Bring back card with Ctrl+Shift+T on the row a promotion left, show bob's dry run, write through bob task demote, and offer Undo.

## Notes

[2026-12-28T00:23:25Z · bob-cli-18w.1.8] PROPOSED FOLLOW-UP: Track the stale #agent fallback under existing bob-cli-18x — npm test and the clean bob-plugins eb5705d0 base both fail scripts/test-ledger-tools-task-tags.cjs:180 against bob-cli 04b1df0f3 because bob now says “Hand to a SASE agent · links it into today”.

[2026-12-28T00:23:41Z · bob-cli-18w.1.8] PROPOSED FOLLOW-UP: Keep the template config watch test alive while it waits — scripts/test-task-templates-store.cjs:225 is cancelled with “Promise resolution is still pending but the event loop has already resolved” on Node 20.19.2 in npm test and on clean bob-plugins eb5705d0. TemplateConfigFile.watch uses persistent: false.

[2026-12-28T01:04:02Z · bob-cli-18w.1.8] Implemented Ctrl+Shift+T Bring back for carried requirements and plain task links. Ledger Tools api.taskDemote v1 and navigation checkTaskDemote/runTaskDemote take {source:{path,blockId}, into:{path,line} or {path,blockId}} (API methods take source and into separately), with Send filing guards and Undo. Real Obsidian in a scratch vault passed light/dark, Enter/Escape, an older Pomodoro refusal, cursor on a shifted drawer note, and Undo across three notes with both the checkout build and updated installed bob. Verified old bob fallback and the existing Send e2e. 137 targeted tests, 75 performance tests, docs:check (450 tests), and sase tool run check 6fd42a358a752f6fd030cd6c7650fcdc passed. Full npm test has only the two clean-base failures noted above. Synced both plugins, dry runs unchanged. No epic symbols. Mobile fallback unit tested only.

## Dependencies

- **Depends on:** [bob-cli-18w.1.2](bob-cli-18w.1.2.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.7](bob-cli-18w.1.7.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.9](bob-cli-18w.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.8/README.md) | [bob-cli-18w.1.8](bob-cli-18w.1.8.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f46f69c`](https://github.com/bobs-org/bob-cli/commit/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5) | docs(tasks): explain how Ctrl+Shift+T brings a task back to its row | [bob-cli-18w.1.8](bob-cli-18w.1.8.md) | 2026-12-27 20:05:14 EST |
| bob-plugins | [`bob-plugins@b4bc37c`](https://github.com/bobs-org/bob-plugins/commit/b4bc37c6ce8aefcf0c6d3a2881c1e55aa6407e06) | feat(navigation): bring a task back with Ctrl+Shift+T and guarded Undo | [bob-cli-18w.1.8](bob-cli-18w.1.8.md) | 2026-12-27 20:05:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.8][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.8/README.md

<!-- sase:referenced-by:end -->
