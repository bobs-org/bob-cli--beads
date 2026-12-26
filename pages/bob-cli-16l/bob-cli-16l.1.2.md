# Bead: bob-cli-16l.1.2 — Work out what each picker row says and does

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.2` · **Size:** medium
**Created:** 2026-12-25 09:40:13 EST · **Closed:** 2026-12-25 10:54:30 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

rows: bob-plugins feat(navigation) adding the pure, fully tested model behind the picker: reading the box, ranking and grouping rows, the create and near-miss rows, and when Enter must ask twice. No visible change yet.

## Notes

[2026-12-25T15:53:56Z · bob-cli-16l.1.2] HANDOFF for bridge, picker and tasks (bob-navigation-hotkeys 2.132.0, src/252-send-task-model.js, not wired to anything yet): (1) First screen: collectSendTaskNotes lists the fileable notes once on open, given today's move entries as `moves`; buildSendTaskNoteRows returns groups and rows whose `action` is move, file or open (pick a section). Move rows carry the unchanged `entry`. At most 50 records show, and `moreRecords` counts the rest. (2) readSendTaskBox splits note, `#` and `+`. resolveSendTaskNote applies the three rules; pass key "Tab" and moved:true when the arrow keys chose the row, so Tab follows it. `#` always lets an exact name win. (3) Sections: loop nextSendTaskSectionRequest(section, replies) until null, one bob call at a time, storing each capture-complete reply under the selector it returned; "" means every section. buildSendTaskSectionRows works at any point, but Enter must wait for `ready`, because a later reply can put a real heading above a new one. (4) capture-complete --cursor is a UTF-8 BYTE offset, so use Buffer.byteLength, not string length. (5) row.section is the quoted title for `bob task merge -s`; area and project sections honour those quotes only after the repair phase. (6) sendTaskConfirmReasons(report, stops) and formatSendTaskConfirm give the ask-twice reasons and prompt. (7) After bob's rows or merge JSON change, run `node scripts/record-send-task-fixtures.cjs`. move-picker-baseline.json was recorded from the picker at 617a6d8d, before any change; do not re-record it.

[2026-12-25T15:54:04Z · bob-cli-16l.1.2] PROPOSED FOLLOW-UP: capture-complete offers no create row for a quoted section that contains a plus on a `>` line — `@dev+x > @sase#"C++"` returns no candidates and no warning, while `#"iOS"` returns a create row; rows also lose their `consequence`. The `+` inside the quotes looks to be read as the `+id` of the destination. Until it is fixed the picker model says "Bob can't file under “C++” here".

[2026-12-25T15:54:13Z · bob-cli-16l.1.2] PROPOSED FOLLOW-UP: a notebook section whose name only starts an existing one cannot be created from the picker — for a notebook with `## Git`, capture-complete returns no create row for `#gi` or `#"gi"`, though its own warning says to write `#"Gi"` to create it. Areas, prose notes and records do return the exact row. Decide whether `>` drafts should return it too.

[2026-12-25T15:54:21Z · bob-cli-16l.1.2] CHECKS: the full unit run failed only `a pane that opens before the vault write takes the edit itself` (flaky, passes alone here and on the clean base; tracked by bob-cli-12q). The perf run failed only `synthetic editor updates fit CPU budgets` (also over budget on the clean base in both of two runs; tracked by bob-cli-w5).

[2026-12-25T15:54:30Z · bob-cli-16l.1.2] Added the pure Send task to… row model in bob-navigation-hotkeys 2.132.0 (252-send-task-model.js, 24 tests), with no visible change. Verified: every one of 297 prefixes from two source notes keeps the top row and the match list of today's move picker; section rows, near misses and refusals replay answers recorded from real bob in a scratch vault; ask-twice reasons replay real dry runs. On the tree rebased onto 84fcf1c7, build check, validate and docs:check pass; unit and perf fail only on the known bob-cli-12q and bob-cli-w5. Deployed with bob plugins sync, no force.

## Dependencies

- **Blocks:** [bob-cli-16l.1.5](bob-cli-16l.1.5.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.2/README.md) | [bob-cli-16l.1.2](bob-cli-16l.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@58dc691`](https://github.com/bobs-org/bob-plugins/commit/58dc69120c648262c687d3d0ec50574f6e677b0a) | feat(navigation): model the rows of the Send task to picker | [bob-cli-16l.1.2](bob-cli-16l.1.2.md) | 2026-12-25 10:55:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.2][1] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-16l.1.4][2] | Handoff note for the bridge phase | 1 |
| read-by | [agent:bob-cli-16l.1.5][3] | Need prior phase results and notes for the picker phase | 1 |
| read-by | [agent:bob-cli-16l.1.6][4] | Need prior and later phase notes for the preview phase | 1 |
| read-by | [agent:bob-cli-16l.1.7][5] | Need earlier phase notes before the tasks phase | 1 |
| read-by | [agent:bob-cli-16l.1.8][6] | Need what earlier phases built so the docs match | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->
