# Bead: bob-cli-18s.1.5 — Ctrl+T in Obsidian

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.5` · **Size:** medium
**Created:** 2026-12-27 09:11:43 EST · **Closed:** 2026-12-27 17:31:27 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

## Description

card: give Bob Chips a cached template store and a small Ctrl+T card that previews a template and adds it with Return.

## Notes

[2026-12-27T22:31:00Z · bob-cli-18s.1.5] HANDOFF for the chip phase (bob-chips): `plugin.templateStore` (TaskTemplateStore, src/086) owns the cached list; `store.template(id)`, `store.onChange(fn)`, `store.isAdding(id)` and `store.add(id, note)` (joins a running add, settles {ok, added, reason}) are what a chip needs. `templatePlan(app, template, note)` (src/087) gives missing, agents, problem and last from the index without bob. `TaskTemplateModal` (src/088) keeps its choice in `selectedId`; `templateOpenCard(plugin)` (src/089) opens it, so ⇧Click only has to pass an id. Colors come from `--bob-add-chip-hue`. bob-command-mode gained `api.commandMode.read(argv, {timeoutMs})` for quiet read-only runs.

[2026-12-27T22:31:10Z · bob-cli-18s.1.5] Checks that fail without this change too, each already tracked, so no new follow-up: task-tags fallback fixture wording (bob-cli-18x, and its cargo timeout bob-cli-10f); editor cursor CPU gate on a loaded apollo (bob-cli-w5); nav-groups tree-index CPU gate (bob-cli-vi); task-status-cycler pane test under load (bob-cli-12q).

[2026-12-27T22:31:27Z · bob-cli-18s.1.5] Ctrl+T card, template store and api.commandMode.read are in bob-plugins (bob-chips 0.17.0, bob-command-mode 0.8.0); bob templates list now says which tasks start an agent. Verified in real Obsidian on Linux (athena, scratch vault, real bob, scripts/obsidian-task-templates-e2e.cjs): Ctrl+T beats New tab; Ctrl+T, w, Return adds one set from a note, and Ctrl+T, p, Return adds with no note open; four fast Returns add one set and type nothing into the note; choosing, typing and scrolling started no bob; a finished set opens; config edits, a broken config and an empty one show correctly. Not tried on macOS. Passed: sase tool run check, bob-cli docs-check, plugin validate and docs:check; plugin unit tests except bob-cli-18x. Timing tests miss their CPU budgets on a loaded apollo with and without this change (bob-cli-w5, bob-cli-vi). Synced with bob plugins sync; the installed bob needs a release with bob templates before the live card lists anything.

## Dependencies

- **Depends on:** [bob-cli-18s.1.3](bob-cli-18s.1.3.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18s.1.6](bob-cli-18s.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.5/README.md) | [bob-cli-18s.1.5](bob-cli-18s.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b74eb45`](https://github.com/bobs-org/bob-cli/commit/b74eb4582db703caee354774202bcac91f437508) | feat(templates): say which tasks of a template start an agent | [bob-cli-18s.1.5](bob-cli-18s.1.5.md) | 2026-12-27 17:32:43 EST |
| bob-plugins | [`bob-plugins@9af38ab`](https://github.com/bobs-org/bob-plugins/commit/9af38ab92b8ecf6accecd5ddd5ecfccf44d7a10d) | feat(bob-chips): add tasks from a template with Ctrl+T | [bob-cli-18s.1.5](bob-cli-18s.1.5.md) | 2026-12-27 17:33:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.5][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-18s.1.6][2] | Find the previous phase's scratch Obsidian test setup and any template store limitations | 1 |
| read-by | [agent:bob-cli-193--1][3] | Verify the template store test came from this phase and check prior evidence before notifying the epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-193.md

<!-- sase:referenced-by:end -->
