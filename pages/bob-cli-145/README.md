# Bead: bob-cli-145 — Alt+\] on a link to an archived task leaves an open task inside done/

[Bead Pages](../README.md) / bob-cli-145

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** medium
**Created:** 2026-12-23 04:19:09 EST

## Description

Proposed by `bob-cli-13p.8` (notes #1 and #2). The phase reproduced it on the clean base
`8fee66db`; the land agent confirmed the code paths.

Alt+] or Alt+[ on a link or embed of an archived task reopens it in place, which leaves an open
task inside `done/<note>_done.md`. Bob treats that file as archived history, so the task drops
out of the live lists. Ctrl+Enter on a link does it right: it restores the task through
`bob task restore -r`.

Two writers in `plugins/task-status-cycler/src/160-plugin-completion.js` skip that route:
`cycleResolvedTranscludedTaskTarget`, and the embed half of Ctrl+Enter
(`closeOrReopenTranscludedTaskLine`). Neither checks `isDoneArchivePath`, which
`162-plugin-completion-restore.js` does. Both already ask about TODOs, so nothing goes live
unasked; the misplaced open task is the defect.

While there, delete `toggleActiveTranscludedTaskOpenDone` and `reopenTranscludedTaskTarget` from
the same file. Nothing in the plugin sources or tests calls them, and the file is near the
1000-line cap.

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/160-plugin-completion.js (cycleResolvedTranscludedTaskTarget, closeOrReopenTranscludedTaskLine)`

In a scratch vault, write `- ![[done/work_done#^host]]` for an archived task and press Alt+[ on it. done/work_done.md now holds an open task.

The reopened task is missing from the live task lists.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-145: Alt+] on a link to an archived task leaves an open task inside done/ [open]"]
```
