# Bead: bob-cli-18w.1.1 — One in-use check, and four CLI bugs fixed

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.1` · **Size:** medium
**Created:** 2026-12-27 13:49:15 EST · **Closed:** 2026-12-27 15:07:53 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

safe-cli: add one case-insensitive "IDs in use" check in bob-cli, then fix the recurrence reset copy (fused lines, copied note IDs) and task split (cross-note clashes, duplicate IDs), with vectors and contract docs.

## Notes

[2026-12-27T19:29:31Z · bob-cli-18w.1.1] PROPOSED FOLLOW-UP: Splitting into another note from a note with no final newline glues the last carried row to the next heading — when the split branch is the last thing in its note and that file has no line ending at the end, the destination gets `  - last child## Next`, so the heading is lost. Reproduced on a throwaway vault with bob 0.10.0+307.g21e50e8, before this phase. See insert_tasks_section_string in src/native/task_split/plan.rs. The bob-plugins split twin likely needs the same fix and a shared SP vector.

[2026-12-27T19:29:42Z · bob-cli-18w.1.1] PROPOSED FOLLOW-UP: Reopening a recurring task cannot take back its new copy when a reset requirement branch stands above one that moved intact — the reversal answers SpawnEdited although nobody edited the copy, because reconstruct_preclose (src/native/task_recur/) puts moved rows before the rows that stayed. Reproduced in a unit probe with no block IDs: `[-] Dropped step` above `[ ] Open step` gives SpawnEdited; the other order gives Pristine. Existed before this phase; the new lifecycle vector uses the order that works.

[2026-12-27T19:29:49Z · bob-cli-18w.1.1] PROPOSED FOLLOW-UP: Moving a task does not repair links that spell its block ID in another case — Obsidian opens [[a#^qa]] and [[a#^QA]] as one link, but moving ^QA from a to b repairs only [[a#^QA]] and leaves the other pointing at the old note. Reproduced with `bob task move --dry-run` on a throwaway vault (link_count 1 of 2). Moved IDs are looked up by exact spelling, so split and archive, which share that lookup, probably do the same (not tested).

[2026-12-27T20:07:53Z · bob-cli-18w.1.1] Done, not yet committed when this note was written: the commit follows through the final declaration.

What changed:
- One case-insensitive "ID in use" check, `src/native/block_ids_in_use.rs`, used by move, split, archive, and the ref reparent and overwrite writers. `^QA` and `^qa` now clash. Capture's move bullets still refuse on a clash.
- Recurrence: a reset copy drops the live ID of every row, notes included, and keeps its line endings (LF and CRLF). IDs in fences stay, the closed occurrence keeps its IDs, and so does a branch that moves intact.
- Split into another note renames each clashing row and repairs links in the owner's note, the moved rows, and third notes. The JSON report has `renamed_block_ids[]`; the human report and the notice name each rename.
- A split of a row whose ID is on another live row is refused with `split_duplicate_id`, naming both lines.

Verified: `sase tool run check` passed (fmt, clippy, all tests, run 2f772b4d142001f3d1a3380bba51b244); `just docs-check` passed. New vectors: split SP80-SP90, two recurrence spawn cases, one lifecycle case, one ID case.

For the plugin phase (bob-cli-18w.1.2):
- "Live row" means outside frontmatter, fences, and multiline comments. Quoted rows count. It follows `live_block_ids`, not `block_ids_in_markdown` as the plan suggested, because the latter skips quoted rows that links can open.
- The split notice is compared exactly and now ends with ` · ^old is now ^new` for each rename.
- Minting an occurrence ID ignores case as well (`id_vectors.json`).
- Copy the changed files under `tests/fixtures/task_split` and `tests/fixtures/task_recur` byte for byte.

Three older defects found on the way are recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Blocks:** [bob-cli-18w.1.2](bob-cli-18w.1.2.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.3](bob-cli-18w.1.3.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.6](bob-cli-18w.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.1/README.md) | [bob-cli-18w.1.1](bob-cli-18w.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6dd8bd9`](https://github.com/bobs-org/bob-cli/commit/6dd8bd9e78333c943ab56fa6cde967440ba3c01d) | fix(tasks): keep block IDs unique when rows are split, moved, or repeated | [bob-cli-18w.1.1](bob-cli-18w.1.1.md) | 2026-12-27 15:09:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.1][1] | Re-check notes and state before recording follow-ups | 3 |
| read-by | [agent:bob-cli-18w.1.2][2] | Compare its recorded follow-ups with the plugin twin before noting mine | 2 |
| read-by | [agent:bob-cli-18w.1.3][3] | What the dependency phase landed | 1 |
| read-by | [agent:bob-cli-18w.1.6][4] | See follow-ups already recorded so I don't repeat one | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.6/README.md

<!-- sase:referenced-by:end -->
