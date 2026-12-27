# Bead: bob-cli-18w.1.1 — One in-use check, and four CLI bugs fixed

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.1` · **Size:** medium
**Created:** 2026-12-27 13:49:15 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

safe-cli: add one case-insensitive "IDs in use" check in bob-cli, then fix the recurrence reset copy (fused lines, copied note IDs) and task split (cross-note clashes, duplicate IDs), with vectors and contract docs.

## Notes

[2026-12-27T19:29:31Z · bob-cli-18w.1.1] PROPOSED FOLLOW-UP: Splitting into another note from a note with no final newline glues the last carried row to the next heading — when the split branch is the last thing in its note and that file has no line ending at the end, the destination gets `  - last child## Next`, so the heading is lost. Reproduced on a throwaway vault with bob 0.10.0+307.g21e50e8, before this phase. See insert_tasks_section_string in src/native/task_split/plan.rs. The bob-plugins split twin likely needs the same fix and a shared SP vector.

[2026-12-27T19:29:42Z · bob-cli-18w.1.1] PROPOSED FOLLOW-UP: Reopening a recurring task cannot take back its new copy when a reset requirement branch stands above one that moved intact — the reversal answers SpawnEdited although nobody edited the copy, because reconstruct_preclose (src/native/task_recur/) puts moved rows before the rows that stayed. Reproduced in a unit probe with no block IDs: `[-] Dropped step` above `[ ] Open step` gives SpawnEdited; the other order gives Pristine. Existed before this phase; the new lifecycle vector uses the order that works.

[2026-12-27T19:29:49Z · bob-cli-18w.1.1] PROPOSED FOLLOW-UP: Moving a task does not repair links that spell its block ID in another case — Obsidian opens [[a#^qa]] and [[a#^QA]] as one link, but moving ^QA from a to b repairs only [[a#^QA]] and leaves the other pointing at the old note. Reproduced with `bob task move --dry-run` on a throwaway vault (link_count 1 of 2). Moved IDs are looked up by exact spelling, so split and archive, which share that lookup, probably do the same (not tested).

## Dependencies

- **Blocks:** [bob-cli-18w.1.2](bob-cli-18w.1.2.md) ◐ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.3](bob-cli-18w.1.3.md) ◐ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.6](bob-cli-18w.1.6.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.1/README.md) | [bob-cli-18w.1.1](bob-cli-18w.1.1.md) | 0 |
