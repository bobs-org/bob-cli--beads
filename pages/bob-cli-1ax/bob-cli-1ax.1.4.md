# Bead: bob-cli-1ax.1.4 — Robot, mark view, and agenda in the Mac app

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.4` · **Size:** medium
**Created:** 2026-12-29 23:10:16 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

mac_agenda: decode marks, draw the robot and the shared mark view, and show them on every agenda task row.

## Notes

[2026-12-30T06:59:09Z · bob-cli-1ax.1.4] PROPOSED FOLLOW-UP: Align docs/task-link-marks.md unknown-kind rule with plan:202612/capture_panel_task_marks.md — docs/task-link-marks.md (line 193, Fields) currently states "A client must skip a mark whose `kind` it does not know", whereas the epic plan states "New kinds can use existing drawing fields without an app release. Fall back from glyph to symbol to text. Skip undrawable marks." bob-mac-capture follows the epic plan (decoding unknown kinds and drawing when glyph/symbol/text is usable, skipping only undrawable marks).

## Dependencies

- **Depends on:** [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.6](bob-cli-1ax.1.6.md) ◐ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.7](bob-cli-1ax.1.7.md) ◐ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.9](bob-cli-1ax.1.9.md) ◐ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.4.md) | [bob-cli-1ax.1.4](bob-cli-1ax.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@024170f`](https://github.com/bobs-org/bob-mac-capture/commit/024170fd4403ea4b22422dbf6bd50fc746ef4156) | feat(agenda): draw Obsidian task marks on agenda rows | [bob-cli-1ax.1.4](bob-cli-1ax.1.4.md) | 2026-12-30 05:23:25 EST |
