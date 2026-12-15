# Bead: bob-cli-6e — athena ~/.ssh/config dangles into the retired ~/Sync tree, so the github-bob vault remote and tailnet aliases never resolve

[Bead Pages](../README.md) / bob-cli-6e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md) · **Size:** small
**Created:** 2026-10-09 22:39:54 EDT · **Closed:** 2026-10-21 12:43:51 EDT

## Description

\## Bug

- **Location:** `~/.ssh/config -> ../Sync/home/.ssh/config (athena); chezmoi private_dot_ssh`

Found by bob-cli-5y.13 (note #4) during the live vault migration and re-verified by bob-cli-5y.land on 2026-10-09 ~22:30 EDT on athena:

\```
$ ls -la ~/.ssh/config
~/.ssh/config -> ../Sync/home/.ssh/config
$ ls ~/Sync/home
"/home/bryan/Sync/home": No such file or directory
$ ssh -G github-bob | grep ^hostname
hostname github-bob          # the alias is defined nowhere
$ git -C ~/bob remote get-url origin
git@github-bob:bobs-org/bob.git
\```

Root cause: `~/.ssh/config` is a 2021-era symlink into the retired `~/Sync/home/` tree, which no longer exists, so the `github-bob` host alias (HostName github.com plus the `~/.ssh/id_bob_vault` key) that the vault's origin URL depends on resolves to nothing. `~/.ssh/tailnet.conf` (chezmoi-managed) still exists, but nothing Includes it, so `ssh mac` fails to resolve as well. The chezmoi `run_onchange` script that ensures `Include tailnet.conf` at the top of `~/.ssh/config` cannot write through a dangling symlink.

Fix in the chezmoi repo (open it with `sase repo open chezmoi`): make `~/.ssh/config` a real chezmoi-managed file (or have the run_onchange script replace a dangling symlink) that Includes `tailnet.conf` and defines `Host github-bob` (HostName github.com, User git, IdentityFile ~/.ssh/id_bob_vault, IdentitiesOnly yes); then `chezmoi apply` and confirm `git -C ~/bob ls-remote origin` and `ssh -G mac` resolve. Working manual check: `GIT_SSH_COMMAND="ssh -i ~/.ssh/id_bob_vault -o IdentitiesOnly=yes" git ls-remote git@github.com:bobs-org/bob.git` succeeds.


Background `bob vault-sync` on athena fails at ls-remote, so athena's vault commits (nightly `bob task archive`, `bob gkeep pull`, agent vault writes) stop reaching origin and the Mac, and Mac edits stop reaching athena. The last athena-authored push was the bob-cli-5y.13 migration commit 9253886, pushed through a /tmp ssh-config shim; the last ordinary `vault(athena)` sync was 2026-10-09 13:01. `ssh mac` (tailnet alias) also fails to resolve.

## Notes

[2026-10-21T16:43:51Z · 12v] 2026-10-21 live read-only verification: ~/.ssh/config is a regular existing file, not the retired Sync symlink. ssh -G mac resolves user bbugyi and kellys-macbook-pro.tail297af1.ts.net; ssh -G github-bob resolves user git and ssh.github.com. bob vault-sync status --json reports last_success_at=2026-10-21T12:42:56-04:00, last_error=null, halted_merge_head=null.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6e: athena ~/.ssh/config dangles into the retired ~/Sync tree, so the github-bob vault remote and tailnet aliases never resolve [closed]"]
```
