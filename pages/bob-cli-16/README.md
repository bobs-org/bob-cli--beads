# Bead: bob-cli-16 — Pomodoro sub-bullet moves and named Pomodoros

[Bead Pages](../README.md) / bob-cli-16

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0eb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0eb.md) · **Assignee:** `bob-cli-16.land`
**Created:** 2026-08-26 10:04:14 EDT · **Closed:** 2026-08-26 11:28:43 EDT
**Plan:** [202608/pomodoro\_bullet\_move.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/pomodoro_bullet_move.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/pomodoro_bullet_move.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-1c][2] | Epic bob-cli-16 added the named-Pomodoro grammar (parsePomodoroEntryLine / formatPomodoroEntryLine in bob-navigation-hotkeys) that this task should mirror, and deferred this item in its plan's Out of scope section. |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/pomodoro_bullet_move.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1c/README.md

<!-- sase:links:end -->

## Description

`<ctrl+shift+m>` on a Pomodoro sub-bullet moves that bullet — and, with a count, the next N sibling bullets — into another open Pomodoro in the same note, or into a new named Pomodoro created just below the current one, and the Pomodoro glossary entry documents named Pomodoros and this keymap.

## Notes

[2026-08-26T15:28:43Z · bob-cli-16.land] Verified all three phases against the source, the commits, and a live run, then checked integration.

VERIFY: Read every child note and the three epic commits in bob-plugins (117e33c engine, 87d38d6 picker/routing/commit, 9ba28c1 docs/version) plus 78e219b in bob-cli. Confirmed in plugins/bob-navigation-hotkeys/main.js: the named-Pomodoro grammar (POMODORO_NAME_SEPARATOR/POMODORO_NAME_MAX_LENGTH at :64, parsePomodoroEntryLine :6451, normalizePomodoroName :6510, formatPomodoroEntryLine :6533), collectPomodoroEntries :6544, findPomodoroBulletContext :6629, discoverMovablePomodoroBulletTargets :6663, planPomodoroBulletMove :6798, createPomodoroBulletMovePickerRows :7124, buildPomodoroBulletMoveNotice :7184, renderPomodoroBulletMovePickerRow :10246, PomodoroBulletMovePickerModal :10399, and the routing/session/commit trio openTaskMoveOrPomodoroBulletPicker :21648 / openPomodoroBulletMovePicker :21660 / commitPomodoroBulletMoveSession :21986. All nine pure helpers are exported from `helpers` (:24174-24185). Both Ctrl+Shift+M callers (:16785 command editorCallback, :19812 counted Vim path) go through the new dispatcher; the hotkey registration test still asserts {Ctrl,Shift}+M. The shared activeTaskMoveDestinationPicker slot guards both pickers with the same count-upgrade rule. styles.css adds only the is-new icon accent and is-status-unscheduled badge; is-unavailable/is-open follow the file's existing unstyled convention (also used by the yank-path picker). Ran npm test (567 pass, 0 fail) and npm run validate (6/6 plugins) in bob-plugins. manifest.json is 1.28.0, README line 16 row and line 22 version sentence and the line 104 Validation sentence all updated, and the deployed ~/bob/.obsidian/plugins/bob-navigation-hotkeys copy is byte-identical to source at 1.28.0, so the phase-3 sync landed. sase/memory/glossary/pomodoro.md is the rewritten 102-word strand covering the grammar, named Pomodoros, past/current/planned, task links, and N<ctrl+shift+m>; `sase memory init --check` reports no drift.

INTEGRATE: Both repos are level with origin/master and clean; nothing landed in bob-plugins or bob-cli after the epic's own commits, so there was no post-start drift to reconcile. Checked every consumer of the Pomodoro entry grammar for tolerance of the new ` — NAME` suffix instead: task-status-cycler (isPomodoroTaskLine/findNextPomodoroLine key off the column-0 checkbox only; getPomodoroCursorTargetCh still lands inside `()`), block-id-prompt (isPomodoroEntryLine matches on the whole-line placeholder-or-range test), and bob-navigation-hotkeys' own isOpenPomodoroLedgerEntryLine / isPomodoroNavigationTaskLine / collectOpenPomodoroRanges. Verified the plan's two explicit "verify this holds, do not fix it" claims empirically rather than by inspection alone: bob-ledger-tools splices by startCh/endCh, and changePomodoroLineUnits(+1) and offsetPomodoroLineRange(+1) both preserve the tail exactly ("- [ ] (**0920-0955** [t:: 35m]) — BODY", "- [ ] (**0921-0951** [t:: 30m]) — BODY"); and `bob pomodoro` on a named entry renders "2320-2350 — BODY" as predicted, since open_ledger_task takes the whole post-checkbox body, task_time_range finds the parenthetical, and clean_task strips the range and bracket fields. The two bob-ledger-tools em-dash-snippet commits that landed the same morning (bc738bb, 2ede7b2) are complementary — they are how ` — ` gets typed — and conflict with nothing here. No bob-cli or cross-plugin change was needed.

LAND: No child bead carried a PROPOSED FOLLOW-UP note. Of the plan's five out-of-scope items, three are already tracked by the project owner in ~/bob/bob.md (a "pomodoro bullet" glossary strand, the <ctrl+shift+]> migration scheduled 2026-09-01) or are speculative feature space (cross-note bullet moves, Pomodoro reordering, the up/down keymaps) and were deliberately not filed; the bob-cli verification item resolved to "holds, no change" above. The one item still worth doing became task bob-cli-1c (feature, small, ready): task-status-cycler's buildPomodoroCompletionPlan still inserts a bare POMODORO_PLACEHOLDER_LINE, so completing a named Pomodoro drops the name from its follow-on. It carries related links to this epic and to bob-cli-a, and its description flags that leaving the successor unnamed is a legitimate triage outcome. `sase bead epic-symbols bob-cli-16` reports no entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-16.1](bob-cli-16.1.md) | Pure named-Pomodoro model, discovery, and planner | ✓ closed | medium | 2026-08-26 | 1 | 1 |
| [bob-cli-16.2](bob-cli-16.2.md) | Picker, routing, and commit | ✓ closed | medium | 2026-08-26 | 1 | 1 |
| [bob-cli-16.3](bob-cli-16.3.md) | Docs, version, sync, and glossary | ✓ closed | small | 2026-08-26 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16: Pomodoro sub-bullet moves and named Pomodoros [closed]"]
    n1["bob-cli-16.1: Pure named-Pomodoro model, discovery, and planner [closed]"]
    n2["bob-cli-16.2: Picker, routing, and commit [closed]"]
    n3["bob-cli-16.3: Docs, version, sync, and glossary [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16.1/README.md) | [bob-cli-16.1](bob-cli-16.1.md) | 1 |
| [bbugyi200.athena.bob-cli-16.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16.2/README.md) | [bob-cli-16.2](bob-cli-16.2.md) | 1 |
| [bbugyi200.athena.bob-cli-16.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16.3/README.md) | [bob-cli-16.3](bob-cli-16.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@117e33c`](https://github.com/bobs-org/bob-plugins/commit/117e33c63c45ddc46ac2d78ff214177559f90b30) | feat(bob-navigation-hotkeys): add named-Pomodoro grammar and bullet-move planner | [bob-cli-16.1](bob-cli-16.1.md) | 2026-08-26 10:56:45 EDT |
| bob-plugins | [`bob-plugins@87d38d6`](https://github.com/bobs-org/bob-plugins/commit/87d38d6de676787997197d2a037ccb25fafd16b1) | feat(navigation-hotkeys): add pomodoro bullet move picker | [bob-cli-16.2](bob-cli-16.2.md) | 2026-08-26 11:12:48 EDT |
| bob-cli | [`78e219b`](https://github.com/bobs-org/bob-cli/commit/78e219b61e4b1482bcf500d26485705420478ff1) | docs(memory): update Pomodoro glossary | [bob-cli-16.3](bob-cli-16.3.md) | 2026-08-26 11:18:40 EDT |
| bob-plugins | [`bob-plugins@9ba28c1`](https://github.com/bobs-org/bob-plugins/commit/9ba28c1dde56fe80533bc11d633720558836a46e) | feat(navigation-hotkeys): release Pomodoro bullet moves | [bob-cli-16.3](bob-cli-16.3.md) | 2026-08-26 11:19:10 EDT |
