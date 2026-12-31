# Bead: bob-cli-1ax.1.6 — Marks in the app's previews

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.6` · **Size:** medium
**Created:** 2026-12-29 23:10:16 EST · **Closed:** 2026-12-30 22:09:26 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

mac_previews: draw marks around the link on Pomodoro block rows and after the title on preview cards, task blocks, and offers.

## Notes

[2026-12-30T22:51:07Z · bob-cli-1ax.1.6--1] PROPOSED FOLLOW-UP: Strip agent wikilinks from preview display titles in bob-cli — preview-marks renders showed raw [[agents/2026/...|🤖 ...]] links still present in display text for pomodoro_close/task_complete unblocked and still_blocked rows, task_complete.text/subtasks/left_open, project_note moved_tasks/linked_tasks, and note_pull.tasks (unlike pomodoro_close/start task rows and agenda titles which already strip them); strip agent links in bob-cli preview display titles while keeping raw task lines untouched.

[2026-12-31T03:09:26Z · bob-cli-1ax.1.6--5] Landed bob-mac-capture commit b4fd9de65df28b5dd664f43cf755613742f0066d ('feat(previews): draw Obsidian task marks on preview rows') on origin/master and verified post-land macOS CI green via './Scripts/macos-ci-check --fresh --landed b4fd9de6' (GitHub Actions run 52877109045 attempt 2: macos and scripts jobs both succeeded after corroborating attempt-1 flake bob-cli-14f). Checked 'sase bead epic-symbols bob-cli-1ax.1.6' (no entries).

## Dependencies

- **Depends on:** [bob-cli-1ax.1.2](bob-cli-1ax.1.2.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [bob-cli-1ax.1.4](bob-cli-1ax.1.4.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.6.md) | [bob-cli-1ax.1.6](bob-cli-1ax.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@b4fd9de`](https://github.com/bobs-org/bob-mac-capture/commit/b4fd9de65df28b5dd664f43cf755613742f0066d) | feat(previews): draw Obsidian task marks on preview rows | [bob-cli-1ax.1.6](bob-cli-1ax.1.6.md) | 2026-12-30 20:15:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ax.1.6--3][1] | Verify bead state and follow-up note before landing bob-mac-capture | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.6.md

<!-- sase:referenced-by:end -->
