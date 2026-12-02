# Bead: bob-cli-s9.15.1.4 — Share task-line mark scans and selection updates

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.4` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST · **Closed:** 2026-12-01 18:46:03 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

task-marks: move freshness, priority, date, task tag/theme, root, progress, unblocked, Today, and snooze mark providers onto shared visible-line facts and bounded invalidation.

## Notes

[2026-12-01T23:46:03Z · bob-cli-s9.15.1.4] Task-marks migrated to shared visible-line facts with bounded invalidation. All 11 providers (freshness, date, task-tag, task-theme, root, progress, unblocked, Today, snooze, snooze-row, snooze-woken) use editorVisibleLineFacts/cached syntax exclusions via new 265b-task-marks-incremental.js helper (registered in fragments.json); selection-sensitive providers update dirty selection/edit/viewport lines with RangeSet mapping, selection-independent providers skip selection-only updates; full-text providers share one document-facts materialization. Verified: npm run build+build:check, validate, docs:check green; test:unit 10848 pass/0 fail; test:perf 35/35 incl. legacy 14ms typing/cursor ceilings; new group probe proves shared scans, selection/edit parity, retained decorations; inventory updated; bob plugins sync deployed (1 copied). Three test stubs gained full line API (tag/root/frees makeDoc); no output changes.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.4/README.md) | [bob-cli-s9.15.1.4](bob-cli-s9.15.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@04d7992`](https://github.com/bobs-org/bob-plugins/commit/04d7992511c4d39dcb4d13e7d20f616cc9a4460e) | feat(ledger-tools): incremental shared task-mark updates via visible-line facts | [bob-cli-s9.15.1.4](bob-cli-s9.15.1.4.md) | 2026-12-01 18:47:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.4][1] | Need full phase scope | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.4/README.md

<!-- sase:referenced-by:end -->
