# Bead: bob-cli-16l.1.4 — Give the plugins every merge destination and a complete Undo

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.4` · **Size:** medium
**Created:** 2026-12-25 09:40:14 EST · **Closed:** 2026-12-25 15:15:18 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

bridge: bob-plugins feat(ledger-tools) extending `api.taskMerge` to sections, notes, and tasks with no ID, adding a reader for the places inside a note, and fixing the Undo on Ctrl+Shift+L merges so it restores every changed file.

## Notes

[2026-12-25T20:14:36Z · bob-cli-16l.1.4] HANDOFF for the picker phases: (1) api.taskMerge in bob-ledger-tools 1.214.0 takes into = {path, blockId}, {path, blockId, drawer}, {note} or {note, section}; a source is a {path, blockId} task or a stable key (path.md@hex8). capability() says whether bob can file; an older bob gets "Update bob to file tasks as notes". places({source, note, place, text}) runs one process at a time, and a replaced waiting request resolves code "superseded": ignore it, it is not an error. (2) In bob-navigation-hotkeys use checkTaskMerge, runTaskMerge and showTaskMergeNotice from src/429d-task-merge-run.js. They save open editors, snapshot planned_paths, and build the all-or-nothing Undo. On code "changed", re-arm the confirm with the new report. (3) docs/bob-navigation-hotkeys.md sits right at its 6000-word lint cap, so new text there needs a trim or another page. (4) The bob installed on apollo (0.10.0+253.g5284715) predates daa7b9073, so filing is refused there until bob is updated.

[2026-12-25T20:14:50Z · bob-cli-16l.1.4] PROPOSED FOLLOW-UP: bob-plugins unit test "every ledger-tools copy of the task_settle fixtures is byte-identical" fails — plugins/bob-ledger-tools/scripts/fixtures/task_settle/README.md lags the bob-cli copy changed by 77eacbfde. This phase touched neither file. In-progress phase bob-cli-16k.1.8 ports those rules and vectors, so it probably needs no new bead; confirm the test is green once that phase lands.

[2026-12-25T20:15:02Z · bob-cli-16l.1.4] PROPOSED FOLLOW-UP: perf test "task TODO marks cost one text check per document version in a note without a marker" (scripts/test-editor-update-cpu-performance.cjs) is timing-sensitive on apollo — run alone 3 times each, it failed 1 of 3 on clean cbb0885b and 0 of 3 with this phase; it also failed once in a full perf run. Same file and cause family as bob-cli-w5. The other known failures seen here are already tracked: bob-cli-12q (task-status-cycler pane test) and bob-cli-w5 (synthetic editor CPU budget).

[2026-12-25T20:15:18Z · bob-cli-16l.1.4] Built in bob-plugins on top of cbb0885b (bob-ledger-tools 1.214.0, bob-navigation-hotkeys 2.133.0). Verified: 11 scenarios in scratch vaults against a real bob built at 11578c97 (new section, task with no ID, notebook, under a notebook note, record, 2 tasks into prose, task, drawer, picked offer, stable keys, places) all pass; in the 9 merges the Undo list equals the changed files, daily note included, and Undo restores every byte. validate and docs:check pass. Unit suite: 14615 pass, 2 fail (task_settle README copy, owned by bob-cli-16k.1.8; load flake bob-cli-12q). Perf suite: 64 pass, 2 fail (bob-cli-w5; TODO-marks timing, which also fails on the clean base). Deployed with bob plugins sync, no force; deployed files match the repo. Not tested in real Obsidian: apollo has neither obsidian nor xvfb, and the plan puts that test in the preview phase.

## Dependencies

- **Depends on:** [bob-cli-16l.1.3](bob-cli-16l.1.3.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16l.1.5](bob-cli-16l.1.5.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.4/README.md) | [bob-cli-16l.1.4](bob-cli-16l.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ca80a02`](https://github.com/bobs-org/bob-plugins/commit/ca80a0235e12122aacaca0703e428c595330f8f3) | feat(ledger-tools): file tasks into sections, notes, and drawers | [bob-cli-16l.1.4](bob-cli-16l.1.4.md) | 2026-12-25 15:16:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.4][1] | Confirm the bead closed | 4 |
| read-by | [agent:bob-cli-16l.1.5][2] | Need prior phase results and notes for the picker phase | 1 |
| read-by | [agent:bob-cli-16l.1.6][3] | Need prior and later phase notes for the preview phase | 1 |
| read-by | [agent:bob-cli-16l.1.7][4] | Need earlier phase notes before the tasks phase | 1 |
| read-by | [agent:bob-cli-16l.1.8][5] | Need what earlier phases built so the docs match | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->
