# Bead: bob-cli-1at — Decay Card stays on screen after D drops the task

[Bead Pages](../README.md) / bob-cli-1at

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1al--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1al.md) · **Size:** small
**Created:** 2026-12-29 18:42:57 EST

## Description

Pressing D (Drop) on the Decay Card cancels the task and logs the drop, but the card stays on screen over the dimmed note until Escape is pressed.

Root cause: `FreshnessDecayCardModal.choose("drop")` leaves closing to the plugin's `onChoose` handler. That handler awaits `applyFreshnessDecayCardChoice` and then closes `this.activeFreshnessDecayCard`. The first line of `applyFreshnessDecayCardChoice` sets that field to null, so the handler finds no card and never calls `close()`. The failed-drop branch has the same problem: it cannot reset `dropDispatched`, so D stays dead on a card whose drop was refused.

Fix: keep the modal in a local variable in `openFreshnessDecayCard` and close (or re-arm) that one. The live e2e (`scripts/obsidian-decay-ladder-e2e.cjs`) reports `wip-drop-card-closed` as skipped while the bug exists and passes it once the card closes; make it a hard check with the fix.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/530-plugin-freshness-refresh-and-decay.js, openFreshnessDecayCard onChoose drop branch and applyFreshnessDecayCardChoice`

Keep a WIP task to its limit, press Alt+F on the next due day, press D. The task becomes [-] with its log entry, but .bob-decay-card-modal is still connected 4.8 s later and close() was never called (Obsidian 1.16.2, athena, isolated vault; same on unmodified c0f05ee8).

Every Drop from the card leaves a dead modal that must be dismissed by hand, and it blocks the next Alt+F. Present since 4ecbf218 (2026-11-24).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1at: Decay Card stays on screen after D drops the task [open]"]
```
