# Bead: bob-cli-1bd — Capture preview cards still show raw \[\[agents/…\|🤖 …\]\] wikilinks in task display titles

[Bead Pages](../README.md) / bob-cli-1bd

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.land/README.md) · **Size:** large
**Created:** 2026-12-30 22:29:32 EST

## Description

Proposed by `bob-cli-1ax.1.6` (Note #1) and verified by `bob-cli-1ax.1.land` in the recorded preview fixtures (`bob-mac-capture` `Tests/Fixtures/preview-marks-close.json`, `preview-marks-complete.json`, `preview-marks-project-note.json`, `preview-marks-note-pull.json`, and `preview-marks-toggle-link.json`).

`src/native/agents/links.rs` states that line-borne `[[<agents.folder>/<YYYY>/<stem>|🤖 <name>]]` links are identity rather than title, so derived display titles strip them through `strip_agent_links` while raw task lines preserve them. `bob capture-pomodoros --tasks` (agenda), `capture-complete` / `capture-related` (pickers), and `pomodoro_close.tasks[].text` / `pomodoro_start.tasks[].text` already strip agent links from display titles, but other capture preview card rows still emit raw `[[agents/…|🤖 …]]` wikilinks in their display text right next to the new rendered robot mark (`marks`):

- `task_complete.text`, `task_complete.subtasks[].text`, and `task_complete.subtasks_left_open[].text`
- `unblocked[].text`, `unblocked[].unblocked_by[].text`, and `still_blocked[].text` (on both `pomodoro_close` and `task_complete`)
- `project_note.moved_tasks[].text` and `project_note.task_links[].text`
- `note_pull.tasks[].text` (and `pull_in.copy.title`)
- `task_toggle` and `pomodoro_link` preview cards (`CaptureTogglePresentation.taskPreviewText` / `CapturePomodoroLinkPresentation`), which slice `task_line` locally because Bob sends no cleaned display title field on those items

Raw Markdown diff lines (`task_line`, `previous_task_line`, `task_blocks[].lines[].text`, `preview_rows[].text`) must keep the saved wikilink untouched, while display-only card titles (and any corresponding consequence/copy titles decided during planning) strip line-borne agent links honoring the configured `agents.folder`.

---

\## Bug

- **Location:** `src/native/capture/task_complete.rs, src/native/capture/dependencies.rs, src/native/capture/project_note.rs, src/native/capture/note_pull.rs, bob-mac-capture Sources/CaptureCore/CaptureTogglePresentation.swift`

Run `bob capture --dry-run --no-clip --format json -- '!bob:complete-parent'` on a vault where `^complete-parent`, its subtasks, and its dependents carry `[[agents/2026/<stem>|🤖 <name>]]` links (or inspect `bob-mac-capture` `Tests/Fixtures/preview-marks-complete.json`, `preview-marks-close.json`, `preview-marks-project-note.json`, and `preview-marks-note-pull.json`). `pomodoro_close.tasks[].text` reads `"Fix launch gate before closing"`, whereas `task_complete.text`, `subtasks[].text`, `unblocked[].text`, `still_blocked[].text`, `project_note.moved_tasks[].text`, `project_note.task_links[].text`, and `note_pull.tasks[].text` still contain raw `[[agents/2026/...|🤖 ...]]` alongside `marks`.

Capture preview cards for task completion, unblocked/still-blocked dependents, project-note moves/links, note-pull offers, and toggle/link transitions display ugly raw `[[agents/2026/<stem>|🤖 <name>]]` Markdown syntax right next to the drawn robot + `@machine` mark, crowding the row and duplicating the agent indicator in both visual cards and VoiceOver summaries.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bd: Capture preview cards still show raw [[agents/…|🤖 …]] wikilinks in task display titles [open]"]
```
