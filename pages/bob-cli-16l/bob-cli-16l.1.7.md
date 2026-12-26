# Bead: bob-cli-16l.1.7 — Merge into tasks and drawers from the same box

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.7` · **Size:** medium
**Created:** 2026-12-25 09:40:15 EST · **Closed:** 2026-12-25 18:06:21 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

tasks: bob-plugins feat(navigation) adding `+` for tasks and drawers, the pre-filled ID prompt, Today successor offers, and filing from a project's own `^prj` task. Cut first if it needs special cases.

## Notes

[2026-12-25T23:05:56Z · bob-cli-16l.1.7] HANDOFF for `guide`: nav 2.136.0 and ledger-tools 1.216.0. docs/send-task.md (bob-plugins) already covers `+` tasks, `#`/Tab drawers, the block ID step, the Today question, and a project's own `^prj` task; docs/develop/validation.md covers the e2e. Facts to keep right elsewhere: `note+` lists a note's open tasks, `note+id#name` its drawers; in a notebook `+` lists notes and files beneath one; prose notes and records have no tasks. A merge into a task needs an ID on both ends, so Enter suggests the missing ones and takes them back on a refusal, Esc, or another row (kept after a timeout; Undo removes them). Filing into a note still never adds an ID (keep_without_id=yes). A `^prj` task has no move rows, asks twice, and its note status follows when the ledger-tools `bob projects sync` runs. A reading merged into another task is canceled, not linked. docs/bob-navigation-hotkeys.md is at its word cap, so its Ctrl+Shift+M line (about line 355) says only that the task moves or is filed.

[2026-12-25T23:06:03Z · bob-cli-16l.1.7] PROPOSED FOLLOW-UP: bob capture-complete refuses a quoted new drawer name that is close to an existing one — `@dev+x > @garden+beds#"Sho"` beside SHOPS still returns `refused: did you mean #shops? write #"Sho" to create Sho`, although that is what was typed and `bob task merge -D Sho` accepts it. The picker works around it; Bob Mac Capture shows the same rows. Recorded in bob-plugins scripts/fixtures/send-task/bob.json (drawers, garden:beds, "Sho").

[2026-12-25T23:06:12Z · bob-cli-16l.1.7] PROPOSED FOLLOW-UP: bob task merge copies the #prj tag when a project's own task becomes a requirement — merging garden_fence:prj into garden:beds writes `- [ ] #prj Mend the fence` under the target. The tag marks a lifecycle task and means nothing on a requirement, so the merge should drop it as it drops #task.

[2026-12-25T23:06:21Z · bob-cli-16l.1.7] Done in bob-plugins (nav 2.136.0, ledger-tools 1.216.0), nothing cut: `+` tasks and `#` drawers from capture-complete, ID step before any write, ask-twice for a re-pointed waiting task, Today offers through the existing successor picker, and `^prj` filing. One write path: bob task merge. Verified: 26 new picker tests plus the updated send-task and task-merge suites; test:unit 14703 pass, 1 fail (bob-cli-12q pane flake, 3/3 pass alone); test:perf 65 pass, 1 fail (bob-cli-w5 CPU budget, also fails on the clean base, same timings in 4 alternating runs); validate and docs:check pass; real-Obsidian e2e on athena passes all 10 scenarios with real bob in a scratch vault, light/dark and wide/narrow; bob plugins sync without -F, deployed files match the build.

## Dependencies

- **Depends on:** [bob-cli-16l.1.6](bob-cli-16l.1.6.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16l.1.8](bob-cli-16l.1.8.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md) | [bob-cli-16l.1.7](bob-cli-16l.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@a84da0d`](https://github.com/bobs-org/bob-plugins/commit/a84da0da9e6f9607731ef44ce4d3c23251e4a9d8) | feat(navigation): merge into tasks and drawers from Send task to… | [bob-cli-16l.1.7](bob-cli-16l.1.7.md) | 2026-12-25 18:07:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.6][1] | Need prior and later phase notes for the preview phase | 1 |
| read-by | [agent:bob-cli-16l.1.7][2] | Confirm the close | 3 |
| read-by | [agent:bob-cli-16l.1.8][3] | Need what earlier phases built so the docs match | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->
