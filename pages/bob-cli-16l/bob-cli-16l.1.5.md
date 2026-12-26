# Bead: bob-cli-16l.1.5 — Send task to… files tasks as notes

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.5` · **Size:** medium
**Created:** 2026-12-25 09:40:14 EST · **Closed:** 2026-12-25 16:03:17 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

picker: bob-plugins feat(navigation) turning the Ctrl+Shift+M picker into Send task to…, with `#` and Tab for sections, filing into sections, notebooks, prose notes and records, landing on the bullet, review parking, and Undo.

## Notes

[2026-12-25T21:02:36Z · bob-cli-16l.1.5] HANDOFF for `preview` and `tasks`: the picker is TaskMoveDestinationPickerModal in bob-plugins plugins/bob-navigation-hotkeys/src/253-send-task-picker.js, its rendering is 252a-send-task-view.js, and what happens after bob writes is 643-plugin-send-task-filing.js. (1) preview: the dry-run strip fits between resultsEl and statusEl, which renderAll() inserts before the footer. fileInto() runs its own checkTaskMerge; a strip that already has a report for the same place can reuse it as this.armed = {key, report, reasons} does. A new row, text or place calls clearAnswer(). (2) tasks: `+` is a stub in handlePickerInput() (box.place === "task"); openPlace()/readSections()/loadSections() assume a section and api.places({place: "task"}) exists. ^prj is still refused by discoverMovableObsidianTaskTargets before the picker opens; sendTaskConfirmReasons already asks for a project. (3) Tests: scripts/test-navigation-send-task-picker.cjs drives keys and text against the scratch vault; add typed text to TYPED in scripts/record-send-task-fixtures.cjs and rerun it for new bob replies. (4) Docs: new page docs/send-task.md, because bob-navigation-hotkeys.md is at its 6000-word cap.

[2026-12-25T21:02:43Z · bob-cli-16l.1.5] PROPOSED FOLLOW-UP: bob task merge gives capture advice in a merge warning — filing a waiting task away from its prerequisite warns "… waited on “Buy a disk”; “Ideas” does not", then "add `&dev:disk`". That token only works in a capture, and the Ctrl+Shift+M picker now shows it in its Enter-again question.

[2026-12-25T21:02:50Z · bob-cli-16l.1.5] PROPOSED FOLLOW-UP: bob-plugins scripts/test-ledger-tools-task-tags.cjs fails on a cold bob-cli build — "the fallback fixture matches bob-cli output for the three-reserved config" runs `cargo run` with a 300 s timeout, and the first build took longer (ETIMEDOUT). It passes in 1.5 s once bob is built.

[2026-12-25T21:02:57Z · bob-cli-16l.1.5] PROPOSED FOLLOW-UP: other bob-cnp pickers show a 4px gap after matched text (dev _loop) — .bob-cnp-row-title is a flex row with a gap, so each highlighted run becomes its own item, and a long name is not cut with an ellipsis. Fixed only for .bob-cnp-send-row here (display: block).

[2026-12-25T21:03:17Z · bob-cli-16l.1.5] Ctrl+Shift+M is now Send task to… (bob-navigation-hotkeys 2.134.0, deployed with bob plugins sync, no -F). VERIFIED: the production picker + ledger-tools API + installed bob 0.10.0+269 in scratch vaults: section, new heading, notebook, notebook section, record, prose, task without an ID, 2 tasks after the question, linked reading, refusals (nothing written, 4 tasks all or none); every Undo restored all files. Review walk: filing parks, a linked reading comes back, a refusal keeps the landing. Unit suite passes on upstream 298b48a2 (task-tags test timed out once on a cold bob build and passed when rerun); validate and the full docs:check pass. Perf passes except the cursor CPU gate already tracked by bob-cli-w5: 6.57 ms here and 6.44 ms on the base against 6.5 ms, and that test does not load this plugin. Look checked in headless Chromium from the real rows and CSS, light and dark, 900 and 390 px. NOT checked in real Obsidian: apollo has none, and the preview phase owns that e2e.

## Dependencies

- **Depends on:** [bob-cli-16l.1.2](bob-cli-16l.1.2.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16l.1.4](bob-cli-16l.1.4.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16l.1.6](bob-cli-16l.1.6.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md) | [bob-cli-16l.1.5](bob-cli-16l.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e177fc8`](https://github.com/bobs-org/bob-plugins/commit/e177fc86a35df7f8f87aff1e65ebb95e4b69daef) | feat(navigation): file a task as a note from Ctrl+Shift+M | [bob-cli-16l.1.5](bob-cli-16l.1.5.md) | 2026-12-25 16:04:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.5][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16l.1.6][2] | Need prior and later phase notes for the preview phase | 1 |
| read-by | [agent:bob-cli-16l.1.7][3] | Need earlier phase notes before the tasks phase | 1 |
| read-by | [agent:bob-cli-16l.1.8][4] | Need what earlier phases built so the docs match | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->
