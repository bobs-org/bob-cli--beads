# Bead: bob-cli-sr.8 — Clips in project-note rows, section lists, and Pomodoro notes

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.8` · **Size:** medium
**Created:** 2026-12-01 12:12:53 EST · **Closed:** 2026-12-02 05:28:16 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-projects: line-owned clips on project-note `## Tasks` rows, their nested lines, and bold sections, while the project parent line stays honestly refused. Also adds section-list slots and bodyless `%n %c` Pomodoro notes.

## Notes

[2026-12-02T10:28:16Z · bob-cli-sr.8] Implemented clip-projects: line-owned clips on project-note Tasks rows/nested/bold sections (parent/move/minting still refuse with invalid_project_note/move_bullet_clip/task_minting_slot, no clipboard read on refuse), section-list slots admit and file directly, bodyless %n %c writes Pomodoro notes with no wrapper. Verified with 7 new corpus tests in clip_surfaces::projects plus all 36 clip_surfaces tests passing, cargo fmt --check and cargo check --tests clean. No epic-symbol leftovers.

## Dependencies

- **Blocks:** [bob-cli-sr.12](bob-cli-sr.12.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.14](bob-cli-sr.14.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.5](bob-cli-sr.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.8/README.md) | [bob-cli-sr.8](bob-cli-sr.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ce09c9c`](https://github.com/bobs-org/bob-cli/commit/ce09c9c84d3340dbdcbf4b7ec8c66561f1613cad) | feat(capture): place line-owned clips on project-note task surfaces | [bob-cli-sr.8](bob-cli-sr.8.md) | 2026-12-02 05:58:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.8][1] | Need final status before closing phase 8 | 3 |
| read-by | [agent:bob-cli-sz.1--1][2] | Check whether the existing clipboard phase tracks the move-bullet failure before noting it | 1 |
| read-by | [agent:bob-cli-sz.1--3][2] | Need existing related bead context before citing it as a follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sz.1.md

<!-- sase:referenced-by:end -->
