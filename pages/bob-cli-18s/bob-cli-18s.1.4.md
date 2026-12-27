# Bead: bob-cli-18s.1.4 — Named templates in the capture panel

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.4` · **Size:** medium
**Created:** 2026-12-27 09:11:43 EST · **Closed:** 2026-12-27 14:30:25 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

## Description

panel: put named templates above the recent ones on the Control-T shelf of Bob Mac Capture, each with its own letter.

## Notes

[2026-12-27T18:29:30Z · bob-cli-18s.1.4] PROPOSED FOLLOW-UP: q does not close the Control-T template shelf — decisions:q-and-ctrl-bracket-mirror-esc makes q mirror Esc where no text is typed, but templateShelfCommand in bob-mac-capture CaptureKeyCommandRouter.swift has no q case, and a full recent list still gives a row the key Q. It predates this phase. Named templates already refuse q as a key.

[2026-12-27T19:30:25Z · bob-cli-18s.1.4--2] Named templates are on the Control-T shelf of Bob Mac Capture, landed as bob-mac-capture 03469d576. Full macOS CI passed on the same files before landing (run 52152851343), and macos-ci-check --landed matched the landed commit to that run. Master CI (run 52159424875) still had its macos job queued at close; it alone checks the landed commit's bundle stamp.

- A named template needs an empty draft, because its @note would move tasks already typed.
- The named list refreshes with the recent ones and when the shelf opens, never on a panel show or while typing.
- A Return pressed before Bob answers is held.
- Scripts/capture-perf-report was NOT run: it needs a live session of the installed app, which agents may not install. "No lane slower" rests on nothing new running on show or per keystroke, not on a measurement.
- The capture-template-shelf-named renders were looked at in light and dark. The rows missing from the -armed and -slot-dots renders are missing on master too.
- The q follow-up is already noted on this bead.

## Dependencies

- **Depends on:** [bob-cli-18s.1.2](bob-cli-18s.1.2.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.4.md) | [bob-cli-18s.1.4](bob-cli-18s.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@03469d5`](https://github.com/bobs-org/bob-mac-capture/commit/03469d576f90d56700030917c55f2800b702506c) | feat(capture): list named templates on the Control-T shelf | [bob-cli-18s.1.4](bob-cli-18s.1.4.md) | 2026-12-27 14:25:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.4--1][1] | Confirm the phase scope and notes before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.4.md

<!-- sase:referenced-by:end -->
