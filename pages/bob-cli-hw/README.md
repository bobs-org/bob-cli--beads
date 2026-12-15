# Bead: bob-cli-hw — Retired x=NAME@N-M teaching rewrites to the invalid x=NAME3=-1 instead of the dash teaching

[Bead Pages](../README.md) / bob-cli-hw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-hj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md) · **Size:** small
**Created:** 2026-11-06 07:42:11 EST

## Description

\## Bug

- **Location:** `src/native/capture_language/past.rs retired @D branch (tail moved to the close part)`

On master 7825a98f (also before epic bob-cli-hj; the branch predates it):

\```sh
BOB_CONFIG_FILE=/nonexistent bob capture-parse -f json -- 'x=build@3-1'
\# `x=build@3-1` is retired: `@` no longer separates a name from its timing; write `x=build3=-1`
BOB_CONFIG_FILE=/nonexistent bob capture-parse -f json -- 'x=build3=-1'
\# `x=build3=-1` is not a task list: write `x`, then comma-separated task numbers, ...
\```

Root cause: the retired-`@D` branch in `src/native/capture_language/past.rs` (the `if let Some(after_at) = e[pos..].strip_prefix('@')` block) moves any tail after the digits to the close part as `={tail}`. That is right for a `~K`/`*P` close tail, but a `-N` offset tail is not a close modifier. Fix: when the tail starts with `-`, compose the retired-`@` rewrite with the dash teaching instead. `x=build@3-1` should teach `x=build3~1` or `x=build3`, matching what `x=build3-1` teaches. Add `x=build@3-1` and `x=build@3-` rows to `src/native/capture_language/tests/past.rs`. docs/capture.md no longer lists `x=build@3-1` under the dash row (the bob-cli-hj lander removed it because it never received that teaching).


A user who follows the teaching for x=build@3-1 gets a second error; low frequency, since @ timing is long retired.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hw: Retired x=NAME@N-M teaching rewrites to the invalid x=NAME3=-1 instead of the dash teaching [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
