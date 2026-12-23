# Bead: bob-cli-13r.1.8 — Draw the answer bullet in Obsidian and protect the type there

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.8` · **Size:** medium
**Created:** 2026-12-22 20:33:27 EST · **Closed:** 2026-12-22 23:14:53 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

plugin-row: copy the vectors into each plugin twin, draw the A mark and ANSWERED pill, and keep a question's type in every Pomodoro gesture.

## Notes

[2026-12-23T04:14:37Z · bob-cli-13r.1.8] PROPOSED FOLLOW-UP: The link picker footer is wrong for an ordinary task in a new Pomodoro — it reads "→ BUILD + WRITE · keeps WRITE · ⌥↵ retype to BUILD", but Enter creates BUILD and writes [type:: BUILD]. describePomodoroThemeFooterPreview (bob-plugins block-id-prompt src/077, called from src/085 updateThemeFooter) is never told that the row is new. It predates this phase; questions are unaffected, because their footer and commit agree.

[2026-12-23T04:14:44Z · bob-cli-13r.1.8] PROPOSED FOLLOW-UP: Question protection is off in Obsidian mobile — mobile cannot read ~/.config/bob/config.yml, so gestures there retype a question like any task and no ANSWERED pill shows. Documented in bob-cli docs/questions.md and bob-plugins docs/question-tasks.md. A fix needs the question type to reach the vault, for example through synced plugin data.

[2026-12-23T04:14:53Z · bob-cli-13r.1.8] Done in bob-plugins (bob-ledger-tools 1.197.0, bob-navigation-hotkeys 2.123.0, block-id-prompt 1.49.0, task-status-cycler 1.69.0; bob-sase needed no change) plus an "In Obsidian" section in bob-cli docs/questions.md. Verified: 16 fixture files byte-identical to bob-cli and every twin matches them; unit suite 810 files, 0 failing; test:perf 62/62 (pill adds 0.05 ms per edit in a note without an answer); validate, build:check and docs:check pass. Real Obsidian in scratch vaults: the look test covers the A mark (open, done, cancelled) and the ANSWERED pill in light and dark, Live Preview and Reading view, plus forced colors, caret reveal and the toggle; TODO marks e2e passes with and without Tasks. Tests show a question keeps its type in the link picker (Enter, Alt+Enter, new entry), Pomodoro move, split and rename, successor retarget and note/inbox moves, and that every gesture retypes as before without a questions: block. bob plugins sync ran without -F; startup smoke passes before and after it. The sync deployed the uncommitted build, because the commit lands with this turn's final declaration.

## Dependencies

- **Depends on:** [bob-cli-13r.1.2](bob-cli-13r.1.2.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.3](bob-cli-13r.1.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.9](bob-cli-13r.1.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.8/README.md) | [bob-cli-13r.1.8](bob-cli-13r.1.8.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b1fe365`](https://github.com/bobs-org/bob-cli/commit/b1fe365020652af224ffa02de678096ef7ba8807) | docs(questions): say how Obsidian protects and marks questions | [bob-cli-13r.1.8](bob-cli-13r.1.8.md) | 2026-12-22 23:16:17 EST |
| bob-plugins | [`bob-plugins@89887ca`](https://github.com/bobs-org/bob-plugins/commit/89887cad53a4adde6d94ccc0fc8a8b05c8b8cadf) | feat(questions): draw a task's answer and keep a question's type | [bob-cli-13r.1.8](bob-cli-13r.1.8.md) | 2026-12-22 23:17:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.8][1] | Confirm the bead closed | 2 |
| read-by | [agent:bob-cli-13r.1.9][2] | See what the plugin phase landed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.9/README.md

<!-- sase:referenced-by:end -->
