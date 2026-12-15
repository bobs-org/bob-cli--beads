# Bead: bob-cli-yo — Native TABLE WITHOUT ID ... FLATTEN still emits the file-link id column in JSON rows

[Bead Pages](../README.md) / bob-cli-yo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** medium
**Created:** 2026-12-15 09:06:11 EST

## Description

Proposed by bob-cli-y6.4 (PROPOSED FOLLOW-UP note #3), triaged by the bob-cli-y6 land agent. Pre-existing; not caused by bob-cli-y6.

---

\## Bug

- **Location:** `src/native/dataview (JSON row builder for FLATTENed TABLE results; vault.rs table_result_markdown honours without_id)`

    bob query --json 'TABLE WITHOUT ID T.text FROM "T" FLATTEN file.tasks AS T'

Headers are `[T.text]` but each JSON row is `[<file link>, <text>]`: the id column is still emitted in the JSON values. Reproduced by the y6.4 worker on the base tree 54f310a12, so it predates bob-cli-y6. The markdown renderer (`src/native/dataview/vault.rs::table_result_markdown`) honours `without_id`; the JSON values path for FLATTENed rows does not, so the defect is somewhere in the JSON row builder for flattened TABLE results.


JSON consumers get rows one cell wider than their headers.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yo: Native TABLE WITHOUT ID ... FLATTEN still emits the file-link id column in JSON rows [ready]"]
```
