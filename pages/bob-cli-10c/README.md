# Bead: bob-cli-10c — Deferred Pomodoro-link cleanup still deletes authored notes under a dedicated link bullet

[Bead Pages](../README.md) / bob-cli-10c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-104.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.land/README.md) · **Size:** medium
**Created:** 2026-12-16 19:32:02 EST

## Description

Proposed by bob-cli-104.4 (note #1, PROPOSED FOLLOW-UP); triaged by the bob-cli-104 land agent.

bob-cli-104.4 (direct_cancel_notes = yes) made direct cancel, cancel labels, project cancel, and the dependency stage keep authored notes under a dedicated Pomodoro link bullet: the link becomes the task's plain display text and the children stay. Deferred Pomodoro-link cleanup was deliberately left unchanged. It still deletes a dedicated link bullet together with its whole authored subtree.

Root cause: `planDeferredPomodoroLinkCleanup` in bob-plugins `plugins/bob-navigation-hotkeys/src/160-pomodoro-reorder.js` keeps notes only when a caller passes `keepNotes: true` (see `deferredPomodoroPreservedNoteReplacement` in `161-pomodoro-cleanup-agreement.js`). The deferral callers do not pass it:
- `src/250-task-move.js:356` (task move)
- `src/219-plugin-project-subtree-writers.js:192,209` (project subtree writers)
- `src/560-plugin-counted-priority-and-roll.js:187,209,512` (counted priority and roll)

The shared vector `deferral-dedicated-bullet-with-children` in bob-cli `tests/fixtures/task_cancel/vectors.json` (byte-copied to bob-plugins) pins the deletion. Rust `task_merge/plan.rs` also calls `prune_daily` without display texts, and the plan told 104.4 to leave it alone.

This conflicts with decisions:consumption-keeps-notes-and-recorded-time, which applies to "bob-cli and bob-plugins writers that consume or retire Pomodoro Task Links" and rejects "remove a link-only bullet with its full subtree".

Fix: confirm with Bryan that deferral and merge count as consumption. If they do, pass `keepNotes` plus the display text at each deferral call site, flip the `deferral-dedicated-bullet-with-children` vector in both repos (byte-identical), decide task_merge too, update docs/task-status-hooks.md and docs/projects.md, then `bob plugins sync`.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/{250-task-move,219-plugin-project-subtree-writers,560-plugin-counted-priority-and-roll}.js planDeferredPomodoroLinkCleanup callers (no keepNotes)`

Run bob-cli tests/fixtures/task_cancel/vectors.json prune vector 'deferral-dedicated-bullet-with-children' (no keepNotes): '- [[cash#^sell-stocks]]' with children '- nested detail' and '- [[cash#^other]]' is deleted whole, while 'dedicated-bullet-with-children' (keepNotes) keeps 'Sell stocks' and both children.

Moving, rolling, or project-deferring a task whose Pomodoro link has authored child notes silently deletes those notes from today's ledger.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10c: Deferred Pomodoro-link cleanup still deletes authored notes under a dedicated link bullet [open]"]
```
