# Bead: bob-cli-16r — Read the vault once in bob records new and update on albums with an area or root field

[Bead Pages](../README.md) / bob-cli-16r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15o.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 08:32:51 EST

## Description

`bob records new` and `bob records update` read every note twice on an album with an `area` or `root` field: once to check the value, and once in `plan_album_write_for_record` (`src/native/records/cli.rs`) to order the index and walk. bob-cli-15o.1.5 measured about 50 ms for each read on 3,200 notes.

`PlanVault::holding` (`src/native/records/area.rs`, added in 5284715ec) lets a plan use areas its caller already holds, and question filing uses it. Do the same here: load one `AreaLookup` for the command and pass it to both steps. Check that a retry after a stale note still reads the vault again.

Found by bob-cli-15o.1.5 (note #3). Area albums read twice before that epic too.

---

\## Feature proposal

Load one AreaLookup per command and pass it to both the value check and the index plan, through PlanVault::holding.

The epic changed question filing, which already reads once. These commands read twice before it, and nothing is wrong in their output.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16r: Read the vault once in bob records new and update on albums with an area or root field [open]"]
```
