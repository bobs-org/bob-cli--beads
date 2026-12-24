# Bead: bob-cli-165 — A half-typed destination after \`\>\` gets a hint about a note that does not exist

[Bead Pages](../README.md) / bob-cli-165

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 16:48:00 EST

## Description

Proposed by bob-cli-152.1.6 (note #3), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

Root cause: `push_next_step_hint` in `src/native/capture_complete/transfer_assist.rs` reads the note, falls back to an empty string when there is none, and then gives the area hint. It should wait until the route names a note.

---

\## Bug

- **Location:** `src/native/capture_complete/transfer_assist.rs push_next_step_hint`

In a vault without `l.md`, run `bob capture-complete` at the end of `@dev+second > @l`. The warning says: type + to merge into a task in l.

A misleading hint on most keystrokes of a destination name.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-165: A half-typed destination after `&gt;` gets a hint about a note that does not exist [open]"]
```
