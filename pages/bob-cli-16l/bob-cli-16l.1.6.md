# Bead: bob-cli-16l.1.6 — Show the real result before Enter

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.6` · **Size:** small
**Created:** 2026-12-25 09:40:15 EST · **Closed:** 2026-12-25 17:12:14 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

preview: bob-plugins feat(navigation) adding the strip that shows the dry run's heading, bullets, effects, and refusals without slowing typing, plus a test of the whole gesture in real Obsidian.

## Notes

[2026-12-25T22:11:09Z · bob-cli-16l.1.6] HANDOFF for `tasks`: the strip is plugins/bob-navigation-hotkeys/src/252b-send-task-preview.js in bob-plugins. (1) SendTaskPreview runs the dry runs: want(into) on every render, take(into) for Enter. Any .md change in the vault empties its results. (2) TaskMoveDestinationPickerModal.placeOf(row) in 253 turns a row into the `into` of bob task merge, so a task or drawer row only needs a new branch there; `highlightedPlace()` decides which rows get a strip. (3) describeSendTaskPreview() already prints target.title and target.section, but not target.drawer, offers, or re-pointed dependents. (4) Unit tests share scripts/send-task-picker-harness.cjs (scene/drive, vault events, saves are in world.calls); real replies come from MERGES in scripts/record-send-task-fixtures.cjs. (5) Real Obsidian: `npm run test:e2e:send-task` on athena, about 20 s.

[2026-12-25T22:11:17Z · bob-cli-16l.1.6] PROPOSED FOLLOW-UP: every bob-cnp picker shows two small flaws in real Obsidian — the filter box has a second grey focus ring inside the purple one, and resting the mouse on the list shows a "Places for this task" tooltip, because Obsidian turns aria-label into a tooltip. Seen in the athena e2e screenshots with the default theme; the cause of the ring was not traced.

[2026-12-25T22:11:25Z · bob-cli-16l.1.6] PROPOSED FOLLOW-UP: bob-plugins `npm run build` and `build:check` take 140-155 s on apollo, and over 2 minutes under load, because scripts/build-plugins.mjs starts one `node --check` per fragment, about 1,600 in a row. Checking in one process or a few at a time would make build, validate and npm test much faster.

[2026-12-25T22:11:40Z · bob-cli-16l.1.6] PROPOSED FOLLOW-UP: bob-plugins `npm run docs:check` can fail on apollo without any docs problem — its managed bob-cli clone runs `cargo build`, which waited over 10 minutes for a host compile slot and then hit the bob-docs time limit. Pointing BOB_CLI_DIR at a checkout that is already built passed.

[2026-12-25T22:12:14Z · bob-cli-16l.1.6] Send task to… (bob-navigation-hotkeys 2.135.0, deployed on apollo with bob plugins sync, no -F) now shows a strip with bob's dry run for the highlighted row: heading, bullets, effects, or the refusal. One dry run at a time, 250 ms after typing stops, and only while every open note is saved. The last strip stays dimmed. Enter reuses a result that still holds; otherwise it saves and checks again.
VERIFIED in real Obsidian on athena (scratch vault and profile, real keys, bob 0.10.0+269) by the new npm run test:e2e:send-task: rows write nothing, # with a new heading in this note, Undo restores every note including Today, a refusal, a task with no ID beside an unsaved note, a move without bob, no renderer errors, light and dark at 1000 and 390 px. Times there: strip 0.4 s after the last key, slowest key 20 ms while bob ran, Enter to the cursor on the bullet 0.3 s.
On a copy of the full vault (9,521 notes) on apollo a dry run takes 1.0 s, and the first one with cold caches took 7.8 s. MAC TIMES NOT MEASURED: the Mac was offline throughout.
Gates: validate and docs:check pass (docs:check with BOB_CLI_DIR on the built host checkout). Unit: 14676 pass, 1 fail, the load flake bob-cli-12q, which passes 3 of 3 alone. Perf: 65 pass, 1 fail, the synthetic editor CPU budget tracked by bob-cli-w5; that test does not read this plugin. An earlier perf run also failed four other timing checks that do not read this plugin either, and they passed on the last run. 15 new strip tests; nine deliberately broken variants (eight in unit tests, one in the e2e) each fail them.
CORRECTIONS to my notes: in note 1, re-pointed dependents do show in the strip, through bob's consequences. In note 2 the two flaws were seen only in this picker; that others share them is inferred from the shared CSS and code.

## Dependencies

- **Depends on:** [bob-cli-16l.1.5](bob-cli-16l.1.5.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16l.1.7](bob-cli-16l.1.7.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md) | [bob-cli-16l.1.6](bob-cli-16l.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e8c9a94`](https://github.com/bobs-org/bob-plugins/commit/e8c9a948a2cccc2e2329c4d33cb24b85cd249081) | feat(navigation): preview a filing in Send task to… before Enter | [bob-cli-16l.1.6](bob-cli-16l.1.6.md) | 2026-12-25 17:13:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.5][1] | Need prior phase results and notes for the picker phase | 1 |
| read-by | [agent:bob-cli-16l.1.6][2] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16l.1.7][3] | Need earlier phase notes before the tasks phase | 1 |
| read-by | [agent:bob-cli-16l.1.8][4] | Need what earlier phases built so the docs match | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->
