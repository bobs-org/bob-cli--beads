# Bead: bob-cli-143 — Mail Close Card closes when Shift, Ctrl or Cmd is pressed on its own

[Bead Pages](../README.md) / bob-cli-143

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** small
**Created:** 2026-12-23 04:18:46 EST

## Description

Proposed by `bob-cli-13p.6` (note #4), confirmed by reading the code, not reproduced in Obsidian.

The Mail Close Card closes as "keep open" when a modifier key goes down by itself. Pressing Shift
to type `Y`, or Ctrl/Cmd for the card's open-in-Gmail shortcut, dismisses it before the second
key arrives.

Root cause: `MailCloseCardModal.handleKey` in `plugins/bob-navigation-hotkeys/src/062-*.js` ends
with `this.keepOpen()` for every key it does not know, with no check for bare modifiers.
`AgentTodoCardModal` in `src/065-agent-todo-card-modal.js` has that check
(`AGENT_TODO_MODIFIER_KEYS`) and can be the model.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/062 (MailCloseCardModal.handleKey)`

Close a Gmail Task in Obsidian so that the card opens, then press Shift alone. The card settles as "keep open".

Shift+Y and the open-in-Gmail shortcut cannot be typed on the card.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-143: Mail Close Card closes when Shift, Ctrl or Cmd is pressed on its own [open]"]
```
