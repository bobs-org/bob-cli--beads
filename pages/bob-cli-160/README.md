# Bead: bob-cli-160 — The \`\\\>\` escape cannot be typed in an editor that runs capture-rewrite

[Bead Pages](../README.md) / bob-cli-160

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 16:46:49 EST

## Description

Proposed by bob-cli-152.1.1 (note #2), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

`docs/capture.md` tells people to type `\>` to keep a line as text. In an editor that runs `capture-rewrite` on each key, the backslash after a task source becomes `%` at once. Pasted text and the command line work. The fix needs a decision: hold the alias back after a transfer source, or offer another escape.

---

\## Bug

- **Location:** `src/native/capture_language/rewrite.rs (backslash alias)`

Run `bob capture-rewrite -f json --cursor 13 -- '@dev+noodle \'`. It returns `@dev+noodle %` with rule `expand_sigil_alias`.

In Mac Capture there is no typed way to file text such as `@dev+noodle > look` as a note.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-160: The `\\&gt;` escape cannot be typed in an editor that runs capture-rewrite [open]"]
```
