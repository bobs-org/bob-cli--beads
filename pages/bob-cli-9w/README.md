# Bead: bob-cli-9w — vault-sync commits a lock-blocked fast-forward's remote changes as a local commit (git 2.47 detached auto-gc holds HEAD.lock)

[Bead Pages](../README.md) / bob-cli-9w

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.121](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.121/README.md) · **Size:** medium
**Created:** 2026-10-19 12:40:26 EDT · **Closed:** 2026-10-21 12:42:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-49][1] | Same vault_sync.rs cycle; each failed loop cycle re-runs run_notify |
| related | [bead:bob-cli-81][2] | This lock race is the trigger that feeds bob-cli-81's ignored-conflict-copy loop; fixing either one stops the Oct 15/19 pattern |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-49/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-81/README.md

<!-- sase:links:end -->

## Description

\## What happens

`bob vault-sync` runs `git fetch` and then `git merge --ff-only refs/remotes/origin/master`.
On athena (git 2.47.3, Debian 13), the fetch can start automatic maintenance *detached*
(`maintenance.autoDetach` defaults to true from git 2.47 on). The background
`git gc --auto --no-detach` runs `pack-refs` and `reflog expire --all`, and the reflog
rewrite holds `.git/HEAD.lock`. When bob's fast-forward runs into it, git updates the index
and working tree to the new commit and then fails to move HEAD:

\```
12:06:18 error: git merge --ff-only refs/remotes/origin/master failed: Updating 9089b66a..18c22602
         Fast-forward
         fatal: update_ref failed for ref 'HEAD': cannot lock ref 'HEAD': Unable to create '/home/bryan/bob/.git/HEAD.lock': File exists.
\```

The next cycle (`run_cycle_inner` in src/native/vault_sync.rs) sees the remote's newer file
versions as staged local edits. It commits them as `vault(athena): …` (2132d58c) and then
merges origin, which by now has later edits to the same files. The result is a both-modified
conflict, and on a `.bob/stats/**/*.jsonl` journal that conflict becomes the endless
bob-cli-81 loop.

\## Evidence

- 2026-10-19: the fetch of 18c22602 at 12:06:18 rewrote all three reflog dirs at
  12:06:18.67–.69. A gc pack (pack-3466f6…) appeared at 12:06:24 and `info/refs` at
  12:06:25. At 12:06:47 athena committed the journal, sase.md, and three other notes, all
  byte-identical to Mac commit 18c22602, on top of HEAD 9089b66a.
- 2026-10-15: same signature. The fetch of 172d136b came at 05:38:57 and a gc pack at
  05:39:10, then athena committed 172d136b's journal, bob.md, and cash.md at 05:39:30.
- Sandbox with athena's git: `git commit` returns before the detached `maintenance run
  --detach` → `gc --auto --no-detach` → `pack-refs` → `reflog expire --all` sequence runs.
  With `maintenance.autoDetach=false`, `reflog expire` finished before `git commit` returned.
- Sandbox: with `.git/HEAD.lock` present, `git merge --ff-only` leaves HEAD at the old commit
  and the change staged. Rerunning the same merge after the lock clears completes cleanly.

\## Fix direction

1. Run bob's vault git commands with `-c maintenance.autoDetach=false -c gc.autoDetach=false`
   (for example via ChildEnv `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_n`). Auto-gc then finishes
   inside the cycle and under bob_sync.lock instead of racing the next git call.
2. When `merge --ff-only` fails with `cannot lock ref`, wait briefly and retry within the
   cycle.
3. Before committing at the start of a cycle, detect a leftover half-applied fast-forward:
   HEAD is an ancestor of origin/master, and every changed path matches origin/master's
   blob. In that case fast-forward instead of committing the remote's content as a local
   change.
4. Add a regression test that holds `.git/HEAD.lock` during the fast-forward.

Operational mitigation, separate and user-gated: set
`git -C ~/bob config maintenance.autoDetach false` and `gc.autoDetach false` on athena.

---

\## Bug

- **Location:** `src/native/vault_sync.rs reconcile_origin_master (git merge --ff-only) and run_cycle_inner (commit of pre-merge changes)`

On athena, see the bob_vault_sync_watch journal at 2026-10-19 12:06:18 ('update_ref failed for ref HEAD: cannot lock ref HEAD ... HEAD.lock: File exists') and commit 2132d58c, whose 5 files match Mac commit 18c22602. Sandbox: touch .git/HEAD.lock, then git merge --ff-only origin/master leaves HEAD behind with the change staged.

athena commits the Mac's edits as its own, which manufactures both-modified conflicts. With a .bob/stats journal involved, that triggers the bob-cli-81 infinite loop (10h45m on Oct 15, 21 min on Oct 19), during which athena neither pushes nor pulls.

## Notes

[2026-10-21T16:42:45Z · 12v] 2026-10-21 backlog audit at bob-cli 2f0751d4: source/history review verifies scoped force-add of quarantine paths, recovery of an interrupted fast-forward before staging or committing, bounded lock retries, foreground Git maintenance in ob::git_command, and a halt after a second interrupted merge of the same SHA. The broken run_notify calls are removed; cross-host alerts remain the distinct feature bob-cli-9x. tests/cli/vault_sync.rs includes ignored-journal conflict, HEAD.lock recovery/retry, and repeated-merge halt regressions; ob.rs covers maintenance argv. Reviewed tests rather than claiming a new suite run. Historical quarantine cleanup remains explicitly user-gated and is not part of these code fixes.

## References

- file:explicit:054c95c808843ddb7b8497fb

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9w: vault-sync commits a lock-blocked fast-forward's remote changes as a local commit (git 2.47 detached auto-gc holds HEAD.lock) [closed]"]
```
