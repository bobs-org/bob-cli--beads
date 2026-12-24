# Bead: bob-cli-152.1.4 — Merge tasks into notebooks

[Bead Pages](../README.md) / [bob-cli-152.1](bob-cli-152.1.md) / bob-cli-152.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.4` · **Size:** medium
**Created:** 2026-12-23 14:47:57 EST · **Closed:** 2026-12-23 23:17:59 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

## Description

notebooks: bob-cli feat(task-merge) adding notebook top-level, section, and note-bullet containers to the merge engine and `bob task merge -i`.

## Notes

[2026-12-24T04:17:25Z · bob-cli-152.1.4] HANDOFF to the capture phase (bob-cli-152.1.5): the merge engine takes notebooks. MergeContainer::Task(note:id) means a note bullet when the note is a notebook; settle_container in src/native/task_merge/note_place.rs does that mapping and must run before planning, as command.rs does in plan_once and execute_live. It is not re-exported from task_merge/mod.rs yet, because nothing outside used it. The guard to lift in capture/transfer.rs plan_explicit_merge is now names_taskless_note (was names_record_or_prose) and still refuses notebooks with merge_note_unsupported. Capture `>` was not changed otherwise.

[2026-12-24T04:17:33Z · bob-cli-152.1.4] Shared placement: notebook placement, the created stamp, near-miss messages, and parent lookup moved out of capture/notebook_note.rs into the pure module src/native/capture/notebook_place.rs, which plain capture and the merge both call. Two bugs that were there before are fixed on the way: `bob capture "@nb Text"` wrote the note inside the frontmatter of a notebook that had a column-zero YAML list and no top-level note, and `bob notebooks check` reported checkboxes inside code nested deeper than three spaces or indented with tabs.

[2026-12-24T04:17:41Z · bob-cli-152.1.4] Behavior change: an open #task that lives in a notebook is now refused as a merge source (notebook_holds_no_tasks), as capture `>` already did. Before, bob task merge accepted it and left a cancelled checkbox in the notebook. The message says to move the task out first with bob task move. glossary:task-merge still names only "a note section" as the note destination; it was left as the readings phase wrote it.

[2026-12-24T04:17:48Z · bob-cli-152.1.4] PROPOSED FOLLOW-UP: Stop reading nested code as a record title — first_heading in src/native/records/show.rs:893 uses rules::track_fence, which misses a code block indented more than three spaces, and it does not stop at the first bullet. Reproduced with the base binary: a record with no H1 and a "# not a title" comment in code nested four spaces under a bullet shows "not a title" as its title in bob records show, and still reports the title as missing. rules::live_lines, added in this phase, skips such blocks.

[2026-12-24T04:17:59Z · bob-cli-152.1.4] bob task merge -i takes a notebook's top level (lab), a section (lab -s Ideas), and a note (lab:id). Verified on the final tree: sase tool run check passed (run 57c2ab785e15b42c036083f886fe435c); just docs-gen is current and just docs-check passed. New vectors MG50-MG54 plus notebook rows in MG44-MG47 cover first run, second run unchanged with zero writes, retry by another name, created and near-miss sections, frontmatter lists, CRLF, checkboxes, readings, several sources, and refusals. CLI tests run bob notebooks check after each write with 0 errors and 0 warnings, and compare the written notes with a plain capture. A before/after run in scratch vaults changed only the intended output. On 150 synthetic notebooks with debug builds, notebooks check (median 672 to 573 ms) and a dry-run capture (49 to 45 ms) were not slower.

## Dependencies

- **Depends on:** [bob-cli-152.1.3](bob-cli-152.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-152.1.5](bob-cli-152.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.4/README.md) | [bob-cli-152.1.4](bob-cli-152.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`78cb170`](https://github.com/bobs-org/bob-cli/commit/78cb17087f233dede31eb50bb76c2d1c6efc4ad0) | feat(task-merge)!: merge tasks into notebooks | [bob-cli-152.1.4](bob-cli-152.1.4.md) | 2026-12-23 23:19:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.4][1] | Check for changes and notes before the final gate | 3 |
| read-by | [agent:bob-cli-152.1.5][2] | Need what the notebook merge phase landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.5/README.md

<!-- sase:referenced-by:end -->
