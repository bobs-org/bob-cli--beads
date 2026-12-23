# Bead: bob-cli-14k — gnome-keyring-daemon on athena has run out of file descriptors and cannot read its keyring

[Bead Pages](../README.md) / bob-cli-14k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) · **Size:** large
**Created:** 2026-12-23 09:29:37 EST

## Description

Proposed by `bob-cli-133.1.3` (note #2). The land agent confirmed it is still happening on 2026-12-23.

The user's `gnome-keyring-daemon` on athena has used every file descriptor it may open, so it can no longer read its own keyring file. The leak looks like event descriptors that are never closed. What creates them is not known. Many short-lived D-Bus clients, such as repeated `secret-tool`, Electron or Obsidian test launches, are one guess. This is host and desktop-session trouble, not a bob-cli defect.

Find what leaks. Restarting the daemon clears it for now. Raising the soft limit only delays it.

---

\## Bug

- **Location:** `athena user session: gnome-keyring-daemon --foreground --components=pkcs11,secrets`

On athena, `ls /proc/$(pgrep -f 'gnome-keyring-daemon --foreground' | head -1)/fd | wc -l` gives 1024, the soft limit. 1,015 of them are `anon_inode:[eventfd]` and 8 are sockets. The daemon (48.0) has run since 2026-12-14. The user journal for the last 3 days has 12,020 keyring lines saying "Too many open files", the latest at 09:20:40 on 2026-12-23 for `login.keyring`.


Apps that ask for a stored secret can fail or stall. The planning run's Obsidian startup timeout happened in the same second as one burst, though no one has proven that link.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14k: gnome-keyring-daemon on athena has run out of file descriptors and cannot read its keyring [open]"]
```
