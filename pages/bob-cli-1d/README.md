# Bead: bob-cli-1d — Document Pomodoro entry-line move/rename in the Pomodoro glossary strand

[Bead Pages](../README.md) / bob-cli-1d

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0el](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0el.md) · **Size:** small
**Created:** 2026-08-26 19:32:38 EDT · **Closed:** 2026-08-27 08:51:20 EDT

## Description

bob-navigation-hotkeys 1.29.0 (shipped per plans/202608/pomodoro_entry_move.md) added a third Ctrl+Shift+M route: placing the cursor on the Pomodoro entry line itself. The sase/memory/glossary/pomodoro.md strand currently documents only the sub-bullet form ("On a sub-bullet, N<ctrl+shift+m> moves it and the next N siblings into another open Pomodoro, or into a new named one below.") and needs a sentence describing the new entry-line behavior.

---

\## Memory update

- **Path:** `glossary/pomodoro.md`

Add a sentence alongside the existing sub-bullet description: on a Pomodoro entry line itself, Ctrl+Shift+M opens the same destination picker; choosing another open Pomodoro moves every sub-bullet the entry owns there and deletes the entry (or just deletes it if it owns nothing movable), while typing a name that is not an existing open Pomodoro's name renames the entry in place instead of moving or creating anything. Any count typed before the keymap is accepted but ignored on an entry line, since the operation is whole-entry.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1d: Document Pomodoro entry-line move/rename in the Pomodoro glossary strand [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2w.land][1] | Need the glossary memory-task path and field shape | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2w.land/README.md

<!-- sase:referenced-by:end -->
