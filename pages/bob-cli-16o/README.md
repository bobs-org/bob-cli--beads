# Bead: bob-cli-16o — bob capture files a task when --help or --dry-run follows unquoted text

[Bead Pages](../README.md) / bob-cli-16o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15o.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 08:32:25 EST

## Description

`bob capture complete --help` files a task instead of printing help. `complete` is not a subcommand (that is `capture-complete`), so both words become the task text. `find_unknown_flag` (`capture_flag_guard`, called from `src/native/capture/mod.rs`) refuses an unknown flag only where the text begins: `bob capture --halp x` refuses, but `complete --help`, `complete -h` and `complete --dry-run` are all captured. The last one writes even though the caller asked for a dry run.

Phase bob-cli-15o.1.5 hit this by mistake and wrote a task to the live `mac_inbox.md` (vault commit 4797012f5, put back in 6814a35e5). The bob-cli-15o.1 land agent reproduced all three in a scratch vault on 8996147f3.

When unquoted text ends in one of capture's own flags, print help or refuse with the `--` hint, and write nothing. After `--` it must stay literal text, and a `--word` inside a sentence must still be captured. bob-cli-c4 only corrected the help wording about this guard.

---

\## Bug

- **Location:** `src/native/capture_flag_guard.rs find_unknown_flag`

In a scratch vault: bob capture complete --help (also complete -h and complete --dry-run) prints 'captured' and adds a task to mac_inbox.md.

A mistyped help or dry-run request writes to the vault.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16o: bob capture files a task when --help or --dry-run follows unquoted text [open]"]
```
