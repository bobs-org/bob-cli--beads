# Bead: bob-cli-1b4 — Two task lines in sase.md were joined to a note bullet within a minute of a task merge

[Bead Pages](../README.md) / bob-cli-1b4

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md) · **Size:** large
**Created:** 2026-12-30 17:14:07 EST

## Description

Found by the `bob-cli-1aq.1` land agent on 2026-12-30 while checking agent ID search on the real vault. Bead `sase-27o` found no task, because its task is no longer a line of its own.

In the vault, `sase.md` line 1049 is a note bullet with two whole task lines joined to its end, with no newline or space before them. They end in `^queue-4x-cap` (a live copy also exists near line 186) and `^fix-sase-27o-2` (no other copy).

Vault history, all on hypnos on 2026-12-30:

- 13:47 `^fix-sase-27o-2` is closed and moves to Done & Canceled (9347cbf4a6).
- 13:50:44 `bob task merge -> sase#^better-roles` puts the cancelled `^generic-roles` right above it (813f2226f6). The file is still correct.
- 13:51:23 the next vault commit joins the `^fix-sase-27o-2` line to the last note of `^generic-roles`, and that task's `closed_at` is gone (2b5b5e8029).
- 13:52:31 the joined text is now two open tasks (3da40b9b28). Vault sync logged "task loss (linked) fix-sase-27o-2" in `_conflicts/sync_conflicts.md`.

The merge commit is correct, so the damage came with a write in the 39 seconds after it. One candidate is an undo or reopen in Obsidian that used positions from before the merge changed the file. A hand edit is also possible. The vault history cannot tell them apart.

Agents may not repair the vault. Bryan has to split line 1049.

---

\## Bug

- **Location:** `Vault sase.md:1049; suspects are the bob-plugins undo and reopen writes after bob task merge`

Not reproduced yet. Try in a scratch vault: close a task, merge another task from the same note so that it lands directly above the closed one, then undo or reopen the closed task within a minute. Evidence: `git show 813f2226f6 2b5b5e8029 3da40b9b28 -- sase.md` in the vault repository.

^fix-sase-27o-2 is no longer a task anywhere, so search, walks and lanes cannot see it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1b4: Two task lines in sase.md were joined to a note bullet within a minute of a task merge [open]"]
```
