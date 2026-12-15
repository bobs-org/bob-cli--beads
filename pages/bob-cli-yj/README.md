# Bead: bob-cli-yj — Task Split cannot carry a note-stamped requirement by its Close Card row key (split\_stale\_ref)

[Bead Pages](../README.md) / bob-cli-yj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** small
**Created:** 2026-12-15 09:05:25 EST

## Description

Proposed by bob-cli-y6.1 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-y6 land agent. Pre-existing; not caused by bob-cli-y6.

---

\## Bug

- **Location:** `src/native/task_split/carry.rs ReqCandidate::key_text; bob-plugins plugins/bob-navigation-hotkeys/src/259-task-split-req-carry.js keyText`

In a note, give a task a requirement whose row text carries a canonical note stamp, e.g.

    - [ ] #task Ship v2 ^ship
      - [ ] *2026-12-13 15:02* — Docs cover every flag

Ask Task Split to carry that req by its Close Card row key (ReqRef::RowKey, the key `task_complete/req_close.rs` builds from the raw `node.text`). The split refuses with `split_stale_ref`.

Root cause: `src/native/task_split/carry.rs:57` stores `key_text: strip_note_stamp(&node.text)` and hashes that through `task_reqs::req_row_key` (line 63), while `src/native/task_complete/req_close.rs` (lines ~438 and ~496) keys rows by `req_row_key(.., &node.text)` with the stamp kept. The bob-plugins twin does the same (`plugins/bob-navigation-hotkeys/src/259-task-split-req-carry.js:284` `keyText: stripNoteStamp(node.text)`, compared at line ~757). Confirmed by the y6.1 worker with a throwaway `carry(ReqRef::RowKey)` probe; split-leak (bob-cli-xy) preserved the key text unchanged, so this predates the epic.

Fix: hash the raw `node.text` in `ReqCandidate::key_text` and the JS `keyText` twin, after checking which key the Close Card carry button actually sends; add a shared task_split vector for a stamped req carried by row key.


Carrying a stamped req into a split from the Close Card refuses, so the user must split by another selector or unstamp the req by hand.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yj: Task Split cannot carry a note-stamped requirement by its Close Card row key (split_stale_ref) [ready]"]
```
