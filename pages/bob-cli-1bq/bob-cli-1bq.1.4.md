# Bead: bob-cli-1bq.1.4 — Find a task in either note

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.4` · **Size:** large
**Created:** 2026-12-31 13:25:46 EST · **Closed:** 2027-01-01 03:24:01 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

locate: in bob-cli, make @owner+id and owner:id find a task in either note on every capture and task command, and refuse the idea note as a capture route.

## Notes

[2027-01-01T08:24:01Z · bob-cli-1bq.1.4--code] Done: `@owner+id` and `owner:id` find a task in either note in capture and in every section-4 command, links and JSON name the real note, and an idea note is refused as a capture route.

VERIFIED
- `sase tool run check` passed (run e22ff2ca60a9d767270e6bb3685ae4ee) on 3cf41341a plus this change, with CI's CARGO_PROFILE_*_DEBUG=0. Eight earlier runs ended when earlyoom stopped rustc for lack of memory on apollo; none of them had a test or lint failure.
- After moving onto 24bcadf86 (only memory text has landed since): 11,884 lib tests and 6,280 tests/cli tests passed, and clippy finished clean without the check's extra clippy denies. The other test targets were not run again there. `just docs-check` passed. Existing capture tests were not edited.
- `sase bead epic-symbols`: no entries.

SPEED (apollo, release, 7211db531 vs this change, clone of the live vault; full table in docs/develop/capture-performance.md)
- No lane's p50 is over 20% slower. Largest: complete-wikilink-note-query +13% (p95 +33%, 12 noisy pairs; it runs no changed code). dry-run-plain 27.9 to 22.7 ms, dry-run-routed 55.6 to 51.2, dry-run-link 70.5 to 70.4, dry-run-transfer-section 1376.6 to 1424.5, parse-plain 16.2 to 15.8, parse-transfer 15.8 to 16.6, dry-run-note-edit 133.9 to 125.8. Output bytes were the same in every lane.
- Pair of 5,000 tasks per note: `@sase+id` of a parked task 226 ms; the same draft by the note's own name took 198 ms before and 217 ms now.

LOOKUPS LEFT ALONE
- Pickers (bob-cli-1bq.1.8): capture_complete/*, capture_drawers, capture_tasks, capture_task_id, capture_targets, capture_caret_goto, capture_block_ids (the lone `^` row prompt still reads the typed note), capture_dependency_tasks, capture_active_tasks, capture_sections, completion/providers.
- Follow a link that names its file exactly: bank/flag_resolve, agents/accept, agents/waits, agents/requests/targets, note_queue/dispatch, capture_pomodoro_name, capture_pomodoros_agenda, capture/unresolved_links, capture/took*, plan_budget/*, pomodoro_themes/agree_apply, ref_library/today, meetings/model, stats/homes.
- Look again in a note that is already settled: the rest of capture/*, questions/file, agents/log_run, task_demote/plan, task_recur/spawn, task_complete/*, task_status_hooks/sync.
- `^prj` only, which never moves: projects/gesture.
- `route_label(` only builds `<route>.md`; capture now corrects the route before it is called.
- bob task move and bob ref reparent destination refusals stay with the gates phase.

BEHAVIOR WORTH KNOWING
- Two names for one task in a target run are refused (`duplicate_capture_target`); in a past link they collapse to one.
- `bob task move SOURCE DEST` with IDs in both notes refuses with the new code `move_two_sources`.
- capture-parse also checks a new row's `^id` against the note the task is really in, as capture does.
- Not handled: a draft that moves a parked task out and then names it by its owner again says "no task", not "already moved". Nothing is written.

Mac Capture: no change expected, because the JSON shape is unchanged and only the values of `route`, `route_label`, `relative_target` and `target` name the idea note. I did not open or run that repository.

## Dependencies

- **Depends on:** [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.8](bob-cli-1bq.1.8.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.4.md) | [bob-cli-1bq.1.4](bob-cli-1bq.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bef91be`](https://github.com/bobs-org/bob-cli/commit/bef91be7ebcf27b38e21933547816ac48339473f) | feat(capture): find a task in either note of an idea note pair | [bob-cli-1bq.1.4](bob-cli-1bq.1.4.md) | 2027-01-01 03:25:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | See sibling phase notes before drilling | 2 |
| read-by | [agent:bob-cli-1bq.1.4--code][2] | Phase being implemented | 3 |
| read-by | [agent:bob-cli-1bq.1.8][3] | See what the lookup phase landed and its notes | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
