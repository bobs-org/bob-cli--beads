# Bead: bob-cli-11v — Capture \* on a task born earlier in the same draft stamps \[fresh::\] on the newborn dependent

[Bead Pages](../README.md) / bob-cli-11v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7f.cld/README.md) · **Size:** small
**Created:** 2026-12-21 08:06:02 EST

## Description

\## Bug

- **Location:** `src/native/capture/dependencies.rs plan_existing_task_dependencies (stamp_fresh ~L3073) via src/native/capture/blocked_tasks.rs`

In a scratch vault (BOB_DIR pointing at a throwaway vault with `home.md` and the Tasks plugin `data.json`), on bob `0.10.0+116.g12682e3`:

\```sh
bob capture -- '@home
- Paint the fence ^fence
- Buy paint *home:fence'
\```

`home.md` then holds `- [?] #task Paint the fence [fresh:: 2026-12-21] [created_at:: …] [created::2026-12-21] … ^fence`, so a task born in this very capture gets a freshness stamp.

The same edge spelled with `&` gets no stamp:

\```sh
bob capture -- '@home
- Buy paint ^paint
- Paint the fence &home:paint'
\```

Here `Paint the fence` is written without `[fresh::]`. Root cause: the `*` path (`src/native/capture/blocked_tasks.rs`) calls `plan_existing_task_dependencies`, which treats the earlier-planned newborn task as an existing dependent. That function calls `stamp_fresh` whenever it changes the child line, fields, or status (`src/native/capture/dependencies.rs` ~3073).


A plain capture is supposed to land in NEW unstamped (decisions:fresh-confirms-at-birth). The `*` spelling of a same-capture edge silently marks the newborn dependent as already reviewed, so it skips the next morning's NEW review. The same edge also produces different vault bytes depending on whether it is spelled `&` or `*`. Fix: skip `stamp_fresh` (and `*`'s link consumption and lane inheritance) when the dependent was created earlier in the same capture batch. research:202612/same_capture_dependencies__cld.md (A4) proposes a `born_together` option for this.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11v: Capture * on a task born earlier in the same draft stamps [fresh::] on the newborn dependent [open]"]
```
