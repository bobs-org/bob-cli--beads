# Bead: bob-cli-18k — Undoing a Task Card change on line 1 can leave an extra character in the note

[Bead Pages](../README.md) / bob-cli-18k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 19:21:26 EST

## Description

Proposed by bob-cli-17y.1.4 (note #2, PROPOSED FOLLOW-UP), triaged by the bob-cli-17y.1 land agent. The epic fixed its own writer and did not cause the rest.

After the first code fence of a session, Obsidian replaces the first character of the note outside the undo history (its `resetSyntaxHighlighting`). Undoing a change that covered character 0 then leaves an extra copy of that character, for example a second `-`.

`applyEditorContentTransaction` in `plugins/bob-navigation-hotkeys/src/180-editor-transactions.js` writes whole lines, through `applyEditorLineChanges` and `planAlignedEditorChanges`. So any gesture that changes a task on line 1 covers character 0. The Agent stage avoids this with `taskCardAgentTrimChange` in `319a-task-card-agent-note.js`, which cuts each change down to the characters that differ.

Fix: apply that trim in the shared helper, so every caller gets it, and drop the Agent stage's own copy. Keep the cursor, selection and one-undo behavior. Check the result in real Obsidian on a scratch vault: a one-line note with a task and a `sase` fence, change the task, undo, and compare the bytes.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/180-editor-transactions.js::applyEditorContentTransaction`

In real Obsidian on a scratch vault, open a note whose first line is a task with a sase fence, the first fence of the session. Change the task with a Task Card stage other than Agent, then undo once. The note starts with an extra '-'. Phase bob-cli-17y.1.4 saw this with the Agent stage before it trimmed its changes.

Rare: only a task on the first line of a note. The note is then left damaged after an undo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18k: Undoing a Task Card change on line 1 can leave an extra character in the note [open]"]
```
