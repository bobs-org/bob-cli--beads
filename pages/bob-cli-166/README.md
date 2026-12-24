# Bead: bob-cli-166 — The \`\<\` source menu offers album rows that start a new record

[Bead Pages](../README.md) / bob-cli-166

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 16:48:15 EST

## Description

Proposed by bob-cli-152.1.6 (note #4), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

72f190ee6 corrected the album rows after `>` and left `<` alone, because its scope was the `>` slot, and its tests pin the `<` rows as unchanged. An album holds no tasks, so the row should probably not be listed after `<`; update that pin with the fix.

---

\## Bug

- **Location:** `src/native/capture_complete/records.rs and engine.rs (merge-in routes)`

Run `bob capture-complete` at the end of `New task < @q`. It lists `❓ New question · 1`, inserts `question/ `, and asks for the next missing field.

The menu leads into record field entry on a line that must name a task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-166: The `&lt;` source menu offers album rows that start a new record [open]"]
```
