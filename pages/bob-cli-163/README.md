# Bead: bob-cli-163 — Plain capture to @ref/note blames a broken album instead of saying ref/ holds references

[Bead Pages](../README.md) / bob-cli-163

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 16:47:29 EST

## Description

Proposed by bob-cli-152.1.5 (note #2), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

`ref/` and `done/` can never be album folders. A `>` line already says so through `kept_folder` in `src/native/task_merge/refusals.rs`. Plain capture could give the same answer, in both `bob capture` and `bob capture-parse`.

---

\## Bug

- **Location:** `src/native/capture_record.rs (album_schema_invalid for ref/ and done/)`

`bob capture --dry-run -- 'look @ref/athena'` answers: `@ref/` cannot claim a record folder: album `ref` is invalid: line ?: … fix the album and retry.

Misleading advice; nothing is written.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-163: Plain capture to @ref/note blames a broken album instead of saying ref/ holds references [open]"]
```
