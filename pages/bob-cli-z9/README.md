# Bead: bob-cli-z9 — Gate notes under a stamped requirement against the req's birth minute, not the owner task's

[Bead Pages](../README.md) / bob-cli-z9

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.land/README.md) · **Size:** medium
**Created:** 2026-12-15 21:41:27 EST

## Description

Proposed by bob-cli-z1.7 (note #2, item 3) and the plan's Follow-ups list, triaged by the bob-cli-z1 land agent.

---

\## Feature proposal

Gate a note bullet written under a requirement against that requirement's effective birth minute (its valid `[created_at::]`, else its parent req's, else the owner task's `created_at`), not always the owner task's. A note added in the same minute as the stamped req it sits under would then stay plain, as a req child written with its head already does.

Today the note gate (Rust `note_stamp::in_birth_minute` / `task_birth_minute` and capture's `owner_born_in_draft`; the cycler's `planOpenLineNoteStamp`) always compares against the owner task. NS37 in tests/fixtures/note_stamp/vectors.json pins that rule: a note under a stamped req belongs to the owner task. So a capture or o/O gesture that adds a req at 12:24 to a 12:12 task, plus a note under that req, writes both `[created_at:: …T12:24]` on the req and a `*… 12:24* —` stamp on the note. Reuse `req_instants::req_effective_birth`. Change NS37 deliberately, update the twins byte-for-byte in every plugin, and update docs/task-instants.md, docs/capture.md, and docs/task-requirements.md.


plan:202612/req_birth_minutes.md settled OQ6 as "child notes still read the owner task's created_at, unchanged". It deferred the nearest-ancestor gate as a follow-up because it changes the already-shipped note gate and its shared NS vectors, and bob-cli-z1 only added the req role.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z9: Gate notes under a stamped requirement against the req's birth minute, not the owner task's [open]"]
```
