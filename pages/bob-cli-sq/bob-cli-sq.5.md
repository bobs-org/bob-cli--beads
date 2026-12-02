# Bead: bob-cli-sq.5 — Anatomy marks infrastructure and log marks

[Bead Pages](../README.md) / [bob-cli-sq](README.md) / bob-cli-sq.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.71.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.71.linker.w0.md) · **Assignee:** `bob-cli-sq.5` · **Size:** medium
**Created:** 2026-12-01 11:51:30 EST · **Closed:** 2026-12-01 15:48:33 EST
**Plan:** [202612/task\_anatomy\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_anatomy_marks.md)

## Description

log-marks: add the Toggle task anatomy marks gate, Live Preview and Reading view row attributes for every non-note role, the log-header glyphs with at-rest emoji suppression and folded counts, and the log-row timeline tick. Includes the look-e2e, plugin docs, and sync.

## Notes

[2026-12-01T20:47:59Z · bob-cli-sq.5--1] PROPOSED FOLLOW-UP: Recalibrate or stabilize the synthetic editor cursor CPU budget — scripts/test-editor-update-cpu-performance.cjs exceeded its 14 ms limit (best 14.74 ms) and reproduced against the clean HEAD main.js; no matching bead exists.

[2026-12-01T20:48:33Z · bob-cli-sq.5--1] Task anatomy vectors, twin copies, and offline E2E contract pass (7/7); build:check and both plugin/CLI docs gates pass; bob plugins sync deployed JS and CSS. Live Obsidian E2E unavailable (Obsidian not installed). npm test's only failure was the editor cursor CPU budget, reproduced against clean HEAD and recorded as a proposed follow-up.

## Dependencies

- **Depends on:** [bob-cli-sq.4](bob-cli-sq.4.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sq.6](bob-cli-sq.6.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sq.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sq.5.md) | [bob-cli-sq.5](bob-cli-sq.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`895b74e`](https://github.com/bobs-org/bob-cli/commit/895b74e0987c9b1ab6bf64b128c2c6d5ec2e39da) | docs(task-anatomy): document log mark geometry | [bob-cli-sq.5](bob-cli-sq.5.md) | 2026-12-01 15:49:59 EST |
| bob-plugins | [`bob-plugins@b3c3bfc`](https://github.com/bobs-org/bob-plugins/commit/b3c3bfc3b9457eac8a692822b1ea94ab17ef477c) | feat(bob-ledger-tools): add task anatomy log marks | [bob-cli-sq.5](bob-cli-sq.5.md) | 2026-12-01 15:50:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sq.5--1][1] | Need the phase scope, design file, and prior notes before continuing the assigned work | 1 |
| read-by | [agent:bob-cli-sq.6][2] | See what log-marks phase did and its notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sq.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.6/README.md

<!-- sase:referenced-by:end -->
