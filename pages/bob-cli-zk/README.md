# Bead: bob-cli-zk — Nested-vault Git skips still say 'vault is not a git worktree' instead of naming the enclosing repository

[Bead Pages](../README.md) / bob-cli-zk

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:18:59 EST

## Description

\## Bug

- **Location:** `task_command_shell, randomize (git.mode not_a_worktree), gmail link, host_catalog, vault_rewrite: callers of ob::detect_git_worktree`

Proposed by bob-cli-z0.1 (note #1, PROPOSED FOLLOW-UP), triaged by the bob-cli-z0 land agent. Since 72ba35417, ob::detect_git_worktree routes through ob::vault_git_root, so a vault nested inside another Git checkout counts as non-Git. The five call sites above then warn 'vault is not a git worktree'. Switching their wording to ob::vault_git_root's result would print ob::NOT_OWN_REPOSITORY ('vault is not its own Git repository; ...') for the nested case. Keep randomize's JSON git.mode value stable (not_a_worktree) or add an additive reason rather than renaming it.

Cosmetic but misleading: in a fixture or scratch vault nested in another repo, the warning suggests there is no Git at all, while the real reason is that the vault is not its own top level. Bryan's live ~/bob is its own top level, so it is unaffected.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zk: Nested-vault Git skips still say 'vault is not a git worktree' instead of naming the enclosing repository [open]"]
```
