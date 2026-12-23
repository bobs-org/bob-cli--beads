# Bead: bob-cli-154 — A crash in the middle of a relation or type rename leaves its journal event behind

[Bead Pages](../README.md) / bob-cli-154

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 13:46:17 EST

## Description

Proposed by bob-cli-13q.1.4 (note 1), triaged by the bob-cli-13q.1 land agent. Root cause: vault_rewrite::run calls the opaque post_write hook after it has written the planned files (src/native/vault_rewrite/guarded.rs, proceed). The rename appends its event there, so the crash intent has no byte image of the journal. This predates bob-cli-13q.1. Likely fix: pass the append as a planned file with exact bytes, the way FileChange::append does for commit_locked. bob-cli-bx wants to move bob ref rename onto the same core, so settle this first or together.

---

\## Bug

- **Location:** `src/native/vault_rewrite/guarded.rs (proceed, post_write); callers src/native/relation_labels/rename.rs and src/native/pomodoro_themes/rename.rs`

From reading the code, not run as a crash drill: stop a rename between the post_write append to .bob/relations/<host>.jsonl or .bob/themes/<host>.jsonl and the commit. Recovery restores the notes and keeps the event, and the next vault sync commits it. In-process: a type rename that fails verification also keeps its event, because the rollback only covers .bob/relations.

The vault then says that a label was renamed while every note still has the old one. Rare, because it takes a crash or a failed verification at that moment.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-154: A crash in the middle of a relation or type rename leaves its journal event behind [open]"]
```
