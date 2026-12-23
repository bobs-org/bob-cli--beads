# Bead: bob-cli-14v — Stop plugin writers from editing a hidden Reading view editor, which Obsidian never saves

[Bead Pages](../README.md) / bob-cli-14v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 12:42:32 EST

## Description

Proposed by bob-cli-13r.1.10 (note 1), triaged by the bob-cli-13r.1 land agent. When a note is open in Reading view its editor is hidden, and Obsidian drops edits made there. Seen on a9692fd8: closing a Task Link struck the link and lost the Done write. d3570220 fixed the closes with cyclerEditorIsHidden. Still open: getOpenMarkdownEditor in task-status-cycler src/120-plugin-dependency-ids.js returns any open pane for dependency ID renames. In bob-navigation-hotkeys only some writers check view.getMode(); audit them, since none is confirmed yet. Share one helper and add a real-Obsidian check with the note in Reading view.

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/120-plugin-dependency-ids.js getOpenMarkdownEditor; bob-navigation-hotkeys writers that take an open pane's editor`

Open a note that depends on a task in Reading view, rename that task's block ID from another pane, then read the file on disk.

A gesture reports success while its edit is lost.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14v: Stop plugin writers from editing a hidden Reading view editor, which Obsidian never saves [open]"]
```
