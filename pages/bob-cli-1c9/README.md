# Bead: bob-cli-1c9 — Move a parked task into a new project note while capturing that note

[Bead Pages](../README.md) / bob-cli-1c9

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** medium
**Created:** 2027-01-02 01:52:24 EST

## Description

\## Feature proposal

Let a new project note take a parked task out of its parent's idea note.

Capturing `@sase^new_prj@` with a `- ^some-id` sub-bullet moves that task from
`sase.md` into the new project note. Once `sase.md` has an idea note, its
parked tasks live in `sase_ideas.md`, and the same capture is refused with
`move_task_missing`. The `- ^` picker leaves those tasks out.

Code: `src/native/capture/project_note.rs`. `resolve_project_note_moves` reads
only the parent note, and `execute_project_note_moves` builds one `MoveRequest`
with a single source. Both need the partner note as a second source. Then the
picker can offer parked tasks, and the limit in `docs/idea-notes.md` ("Moves
under a project note") goes away.

Until then, `bob task move` and Ctrl+Shift+M can move a parked task into the new
project note after it exists.


The idea-notes epic (`bob-cli-1bq.1`) left this out on purpose and documented
it. Phase `bob-cli-1bq.1.8` proposed it in note #2. It needs a mover that reads
two source notes in one capture, and two other ways to move the task exist.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c9: Move a parked task into a new project note while capturing that note [open]"]
```
