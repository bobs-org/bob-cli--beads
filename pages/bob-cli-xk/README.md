# Bead: bob-cli-xk — Shared vault cache never removes directories of vaults that no longer exist

[Bead Pages](../README.md) / bob-cli-xk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** medium
**Created:** 2026-12-12 20:15:57 EST

## Description

Proposed by bob-cli-x9.7 (PROPOSED FOLLOW-UP note #1), checked and triaged by the bob-cli-x9 land agent.

**Root cause.** `src/native/vault_cache.rs` keeps one directory per vault path and sweeps only its own stale temp files. Nothing removes the directory of a vault that no longer exists. Test and scratch vaults live at unique temporary paths, so every run that does not isolate `XDG_CACHE_HOME` leaves directories behind. The old Log Recall catalogs grew the same way until bob-cli-ua added a sweep.

**Fix options.** Record the vault path in the directory and, on admitted writes, remove a bounded number of directories whose vault path is gone and whose files are old. Respect `BOB_NO_CACHE=1` and the write-admission rule, and never remove a directory whose vault might only be unmounted without an age limit. Also check which callers run without an isolated cache home. Update `docs/develop/vault-cache.md`.

---

\## Bug

- **Location:** `src/native/vault_cache.rs (per-vault directories under the bob-cli cache)
`

On athena on 2026-12-12 the shared vault cache held 17,716 directories using 275 MB, up from 17,477 and 272 MB about three hours earlier. Almost all belong to temporary test vaults that no longer exist.


Unbounded growth on every development host. No wrong results.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xk: Shared vault cache never removes directories of vaults that no longer exist [ready]"]
```
