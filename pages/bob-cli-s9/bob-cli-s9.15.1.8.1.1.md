# Bead: bob-cli-s9.15.1.8.1.1 — Real-Obsidian viewport and selection probe

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) / bob-cli-s9.15.1.8.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) · **Assignee:** `bob-cli-s9.15.1.8.1.1` · **Size:** medium
**Created:** 2026-12-02 06:51:34 EST · **Closed:** 2026-12-02 08:44:32 EST
**Plan:** [202612/editor\_acceptance\_real\_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)

## Description

viewport-probe: author and run a focused real-Obsidian runner that proves incremental editor decorations stay correct across scrolling, folds, edits above the viewport, undo/redo, Source mode, multiple selections, file switches, plugin reload, and metadata/time-only refresh.

## Notes

[2026-12-02T12:36:58Z · bob-cli-s9.15.1.8.1.1--1] Verification progress: npm ci restored the locked @codemirror/state dependency missing from node_modules; npm test, npm run validate, and npm run docs:check passed. The first real-Obsidian viewport attempt failed before step capture because the synthetic bank heading used a comma that bankParseDayHeading does not accept. Fixed the fixture to emit the canonical heading and strengthened its assertion; npm run build, focused helper tests (3/3), offline self-test, and bob plugins sync passed after the fix. Runner outcome so far: test:e2e:editor-viewport | failed | 1 attempt | fixture heading format fixed; repeat and full monitored verification pending. No phase symbols remain.

[2026-12-02T13:44:20Z · bob-cli-s9.15.1.8.1.1--5] REAL-OBSIDIAN VIEWPORT OUTCOMES

| Runner | Result | Attempts | Failure disposition |
| --- | --- | --- | --- |
| `npm run test:e2e:editor-viewport` on current bob-plugins tree | Failed | 2: initial monitored run `t7rj824wqh5y` and retry `tymra56v2mq5` | Both stopped at the initial snapshot with `initial viewport is missing expected decoration family bob-run-chip`. |
| Current viewport harness against pre-epic base `52934af1650fbb01060701047cf6e42ec8239ffd` | Failed | 1 clean-base reproduction | Same error on a detached worktree at that exact bob-plugins commit. The runner was added after the base, so the current harness was copied into the isolated worktree. `BOB_CLI_DIR` was set to the worktree; this runner does not read that variable. |

Disposition: pre-existing relative to the pre-epic base; no renderer change is warranted. The viewport scenarios after the initial snapshot were not exercised. `npm run build`, `npm test` (449 passed, 1 skipped), `npm run validate`, and `docs:check` passed. `bob plugins sync` passed with 0 copied, 0 skipped, and 34 unchanged. `sase bead epic-symbols bob-cli-s9.15.1.8.1.1` found no entries.

PROPOSED FOLLOW-UP: Diagnose why the real-Obsidian probe DOM wait finds a `.bob-run-chip` but its initial visible snapshot omits that decoration family; reproduce and address the baseline behavior before claiming the later viewport scenarios. Related prior bead: closed `bob-cli-nu.4.1.3` (shared command-chip Live Preview rendering); no active exact-match tracking bead was found.

[2026-12-02T13:44:32Z · bob-cli-s9.15.1.8.1.1--5] Recorded the viewport outcome table and pre-existing failure follow-up. The exact pre-epic base reproduced the missing bob-run-chip snapshot; package/docs gates and bob plugins sync passed. No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.1.md) | [bob-cli-s9.15.1.8.1.1](bob-cli-s9.15.1.8.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@429a33d`](https://github.com/bobs-org/bob-plugins/commit/429a33de8561adb484623c0faf2f712be125aa02) | test(plugins): add real Obsidian viewport acceptance | [bob-cli-s9.15.1.8.1.1](bob-cli-s9.15.1.8.1.1.md) | 2026-12-02 07:17:55 EST |
| bob-plugins | [`bob-plugins@513c694`](https://github.com/bobs-org/bob-plugins/commit/513c694198e6274be65c01b6a2474bb95d1320a7) | fix(editor-viewport): use parser-compatible bank heading | [bob-cli-s9.15.1.8.1.1](bob-cli-s9.15.1.8.1.1.md) | 2026-12-02 07:38:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.1--1][1] | Need the phase scope, design file, notes, and prior work before finishing monitored verification | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][2] | Need all parent descendant scope and notes | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
