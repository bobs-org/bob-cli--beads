# Bead: bob-cli-15c — vault-sync drops a merge fix that was staged with git add but not committed

[Bead Pages](../README.md) / bob-cli-15c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q.1.land--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.land.md) · **Size:** small
**Created:** 2026-12-23 15:58:54 EST

## Description

When vault-sync takes back an unfinished merge, rebase, or cherry-pick, it first sets aside text somebody typed. It skips a note whose text equals the index, because Git stages the notes it merged itself. A note fixed by hand and then staged with `git add` looks the same, so `--abort` drops it. Nothing is copied, listed, or announced.

This predates bob-cli-13q.1, which made unstaged text a listed conflict and kept the skip on purpose. `docs/vault-git-sync.md` ("Text typed meanwhile") documents the limit.

Root cause: `preserve_worktree_before_abort` in `src/native/vault_sync.rs` passes over entries whose worktree equals the index, and `is_from_git` in `src/native/vault_sync/records.rs` accepts stage `:0` as Git's own text.

Likely fix: stop trusting stage 0. Compare a staged note with `AUTO_MERGE`, `HEAD`, and the other side's version instead, and set it aside when it is none of them. `AUTO_MERGE` holds what Git merged, also for notes without conflicts. When `AUTO_MERGE` cannot be read, keep a copy. Then update the docs paragraph.

A second unfinished merge of the same SHA halts sync, so only the first one after a stop is affected.

---

\## Bug

- **Location:** `src/native/vault_sync.rs preserve_worktree_before_abort, src/native/vault_sync/records.rs is_from_git`

In a throwaway vault with one task line: commit `Mend it` locally and `[/] Mend` on origin, run `git merge origin/master` (it stops), write `- [/] #task Mend it with wire ^mend` into the note, `git add` it, and run `bob vault-sync`. The cycle succeeds, says "nothing set aside", and "with wire" is nowhere outside `.git`. Without the `git add`, the text is kept in `_conflicts/` and recorded. Seen on 2026-12-23 with a build of f4227af1c plus the bob-cli-13q.1 landing change.


Anyone who finishes a stopped vault merge by hand and runs git add, but not git commit, before the next sync cycle loses that text.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15c: vault-sync drops a merge fix that was staged with git add but not committed [open]"]
```
