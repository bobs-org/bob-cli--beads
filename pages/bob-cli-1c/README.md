# Bead: bob-cli-1c — Carry a completed Pomodoro's name onto the follow-on placeholder in task-status-cycler

[Bead Pages](../README.md) / bob-cli-1c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16.land/README.md) · **Size:** small
**Created:** 2026-08-26 11:27:55 EDT · **Closed:** 2026-09-06 15:18:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-16][1] | Epic bob-cli-16 added the named-Pomodoro grammar (parsePomodoroEntryLine / formatPomodoroEntryLine in bob-navigation-hotkeys) that this task should mirror, and deferred this item in its plan's Out of scope section. |
| related | [bead:bob-cli-1o][2] | Both touch buildPomodoroCompletionPlan in task-status-cycler and could collide in the same release. |
| related | [bead:bob-cli-1p][3] | Both touch task-status-cycler Pomodoro completion helpers and could collide in the same release. |
| related | [bead:bob-cli-a][4] | Same file and plugin (plugins/task-status-cycler/main.js); a fix here touches the same Pomodoro completion helpers. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-16/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1o/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1p/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a/README.md

<!-- sase:links:end -->

## Description

Proposed by epic bead bob-cli-16 (Pomodoro sub-bullet moves and named Pomodoros) at landing, from its plan's "Out of scope" section, which asked the land agent to file the item via /sase_new_task if it still looked worth doing.

Named Pomodoros (`- [ ] () — NAME`) exist as of bob-navigation-hotkeys 1.28.0, but `task-status-cycler`'s Ctrl+Enter completion path still creates the follow-on Pomodoro as a bare unnamed `- [ ] ()`, so a completed named Pomodoro's successor loses the name.

---

\## Feature proposal

When `Ctrl+Enter` completes a named Pomodoro (`- [ ] (**0920-0950** [t:: 30m]) — VERIFY`), the follow-on placeholder that `buildPomodoroCompletionPlan` inserts should carry the same name forward: `- [ ] () — VERIFY`. Today it always inserts a bare `- [ ] ()`, so the name is silently dropped and an unfinished VERIFY session continues as an unnamed Pomodoro.

Precise root cause and change site: `plugins/task-status-cycler/main.js` in the `bob-plugins` repo. `buildPomodoroCompletionPlan` (~line 3284) pushes an `insertLines` edit whose first line is the module-level constant `POMODORO_PLACEHOLDER_LINE = "- [ ] ()"` (~line 66), unconditionally. The fix reads the completed entry line's optional ` — NAME` suffix and formats the inserted entry with it, mirroring `formatPomodoroEntryLine` / `parsePomodoroEntryLine` in `plugins/bob-navigation-hotkeys/main.js` (~lines 6451 and 6533), which epic bob-cli-16 added as the canonical named-Pomodoro grammar. Add coverage in `scripts/test-status-cycler*.cjs`, bump the `task-status-cycler` manifest, and run `bob plugins sync`.

Open design question for triage: inheriting the name is the reading this bead recommends (a session named VERIFY that runs out of time continues as VERIFY), but "a fresh Pomodoro is a fresh purpose, so leave it unnamed" is an equally coherent answer. If the project owner prefers the current behavior, close this bead as canceled rather than launching it.


Epic bob-cli-16 introduced named Pomodoros and the `<ctrl+shift+m>` bullet-move keymap in the `bob-navigation-hotkeys` plugin. Its plan (`202608/pomodoro_bullet_move.md`) listed this under "Out of scope" because the completion path lives in a different plugin (`task-status-cycler`) with its own manifest, tests, and sync, and because whether a follow-on Pomodoro should inherit its predecessor's name is a product decision rather than part of shipping the keymap. The epic's land agent verified the deferral still stands at close and filed this proposal.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c: Carry a completed Pomodoro's name onto the follow-on placeholder in task-status-cycler [closed]"]
```
