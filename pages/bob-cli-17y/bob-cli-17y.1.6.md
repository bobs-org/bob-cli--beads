# Bead: bob-cli-17y.1.6 — One linked task

[Bead Pages](../README.md) / [bob-cli-17y.1](bob-cli-17y.1.md) / bob-cli-17y.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.6` · **Size:** small
**Created:** 2026-12-26 13:23:46 EST · **Closed:** 2026-12-26 16:29:28 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

## Description

linked: make the Agent stage work on a Task Link with one target through a guarded write to the target's note.

## Notes

[2026-12-26T21:29:04Z · bob-cli-17y.1.6] PROPOSED FOLLOW-UP: runInboxRoutedCommit in bob-navigation-hotkeys (src/455-picker-inbox-route-gate.js) runs a write a second time when it throws, then returns false with no message — when no inbox route applies, the try around `await runWrite()` catches the write error and calls it again. A failed Task Card write (a full disk, for example) is silently tried twice. The Agent stage now catches its own file errors and says "Could not update the task". Other stages still depend on this path.

[2026-12-26T21:29:10Z · bob-cli-17y.1.6] PROPOSED FOLLOW-UP: the Task Card does not open on a Task Link to a closed task, so `a` cannot show that task its agents from the link — openLinkPicker refuses closed targets for every stage, and this phase kept that. On the task itself, a closed task with an agent still opens the run face.

[2026-12-26T21:29:17Z · bob-cli-17y.1.6] For phase finish (17y.1.7): the linked note code is src/355d-picker-task-card-agent-target.js. The user docs are the "On a Task Link" section in docs/task-card-agent-runs.md, linked from docs/task-card.md. scripts/obsidian-task-card-agent-e2e.cjs has a `linked` group (8 cases) and the gallery has 4 `linked-` cases; run the gallery under xvfb-run. In a 760 px high window the linked Waiting face has one more header line and scrolls slightly, so look at that one in the beauty pass. docs:check passes in full now.

[2026-12-26T21:29:28Z · bob-cli-17y.1.6] On a Task Link with one target the Agent stage reads, checks and writes the target's own note: its open editor (one undo step), or one vault.process that repeats the whole-note, TODO, agent and session checks inside the write. The note is named under the title, e opens it with the caret in the recipe, and several targets keep the counted reason. The link line is never written. bob-navigation-hotkeys 2.142.0. Verified in bob-plugins: test:unit 15057 pass, 0 fail, 7 skipped, plus 20 of 20 in the new linked test file after its last additions; test:perf 74 of 74; validate, build:check and the full docs:check pass; real Obsidian on a scratch vault 27 of 27 (8 new linked cases); 11 deliberately broken guards were each caught by a test; 16 linked gallery images looked at in light, dark, narrow and forced colors. Synced to the vault without -F and the files match.

## Dependencies

- **Depends on:** [bob-cli-17y.1.5](bob-cli-17y.1.5.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-17y.1.7](bob-cli-17y.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md) | [bob-cli-17y.1.6](bob-cli-17y.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@6f56d96`](https://github.com/bobs-org/bob-plugins/commit/6f56d96ae17e97375f65420f58b05d06b59f7446) | feat(bob-navigation-hotkeys): launch agents through a Task Link | [bob-cli-17y.1.6](bob-cli-17y.1.6.md) | 2026-12-26 16:30:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17y.1.5][1] | See what sibling phases landed and noted | 1 |
| read-by | [agent:bob-cli-17y.1.6][2] | Confirm the phase closed | 3 |
| read-by | [agent:bob-cli-17y.1.7][3] | Sibling phase notes for docs and proof phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md

<!-- sase:referenced-by:end -->
