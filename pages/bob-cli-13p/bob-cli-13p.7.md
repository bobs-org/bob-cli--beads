# Bead: bob-cli-13p.7 — Warn when Obsidian turns tagged text into a task

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.7` · **Size:** medium
**Created:** 2026-12-22 16:25:56 EST · **Closed:** 2026-12-23 01:19:30 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

promote: ask once when a split, requirement carry or bullet promotion creates a live agent request.

## Notes

[2026-12-23T06:18:41Z · bob-cli-13p.7] PROPOSED FOLLOW-UP: `bob bank flag` can create a live #agent task with TODOs without asking — src/native/bank/flag.rs builds the task from typed text (Obsidian "Bank: flag rows" shells out to it) and never calls the task_todos confirm path that capture uses. It is the only task creator found in the phase audit that arms a task unasked. The fix belongs in bob-cli, so it was out of scope for this bob-plugins phase.

[2026-12-23T06:18:54Z · bob-cli-13p.7] PROPOSED FOLLOW-UP: test-task-status-cycler-today-links "a pane that opens before the vault write takes the edit itself" is already tracked by bob-cli-12q, and now has a reliable repro — run alone with --test-name-pattern it fails 20/20 on clean base 8d758df8 and on this tree; the whole file passes 12/12 on both. The harness echoes a vault write back on a 5 ms setTimeout, and a slow first call loses that race.

[2026-12-23T06:19:06Z · bob-cli-13p.7] PROPOSED FOLLOW-UP: bob-plugins CPU budgets still fail on loaded apollo and are not caused by this phase — "synthetic editor updates fit CPU budgets" and "expanded editor workload" (cursor+scroll 57.8 ms vs 54) fail on clean base 8d758df8 and on this tree (see bob-cli-w5); "tree index builds 8,000 files within 30 ms" failed on the clean base and passed here on the same run (see bob-cli-vi).

[2026-12-23T06:19:19Z · bob-cli-13p.7] HANDOFF for bob-cli-13p.8: task-status-cycler src/144a-plugin-agent-todo-guard.js has the shared pieces for reopens: askTodoGuard(request), writeAfterTodoCheck(editor, view, contents, write) and the missing-API Notice with "Try again". taskSplit is v2: confirmCarries asks once for many carries and carryReq takes that approval. No Obsidian or browser runs on this machine, so the card was tested only through the harness, never in the real app; that includes the card opening over the demotion section picker.

[2026-12-23T06:19:30Z · bob-cli-13p.7] Obsidian now asks once before a split, a requirement carry, a bullet conversion or a project promotion creates a live #agent task with TODOs; moves and demotions stay quiet, and cancelling a carry leaves the task closed. bob-navigation-hotkeys 2.125.0, task-status-cycler 1.70.0. Verified: npm ci, build, build:check, validate (14/14) and docs:check pass; the 25 new tests pass; bob plugins sync deployed with no refusal. test:unit: 14022 of 14032 pass, 1 fail, a timing race that also fails on the clean base (bob-cli-12q). test:perf: 3 CPU-budget failures under load, all reproduced on the clean base (bob-cli-w5, bob-cli-vi). Not verified: the card in a real Obsidian window, since none runs on this machine. Changes were uncommitted at close; the turn's final declaration commits them.

## Dependencies

- **Depends on:** [bob-cli-13p.6](bob-cli-13p.6.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.8](bob-cli-13p.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.7/README.md) | [bob-cli-13p.7](bob-cli-13p.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@8fee66d`](https://github.com/bobs-org/bob-plugins/commit/8fee66db87c983b6cb5224b9b3ab07c9e725b683) | feat(tasks): ask before tagged text becomes a live agent task | [bob-cli-13p.7](bob-cli-13p.7.md) | 2026-12-23 01:20:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.6][2] | Sibling phase notes for context | 1 |
| read-by | [agent:bob-cli-13p.7][3] | Check notes on my phase | 5 |
| read-by | [agent:bob-cli-13p.8][4] | Need the notes of the dependency phase I build on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md

<!-- sase:referenced-by:end -->
