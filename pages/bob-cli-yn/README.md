# Bead: bob-cli-yn — Native bob query date("today"), date("now"), and file.ctime/mtime/cday use UTC instead of Bob-local time

[Bead Pages](../README.md) / bob-cli-yn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** small
**Created:** 2026-12-15 09:06:05 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-yp][1] | Same native Dataview temporal typing area (temporal.rs) from bob-cli-y6.4 |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yp/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.4 (PROPOSED FOLLOW-UP note #2), triaged by the bob-cli-y6 land agent. Pre-existing; not caused by bob-cli-y6.

---

\## Bug

- **Location:** `src/native/dataview/functions/scalar.rs date_from_text; src/native/dataview/index.rs system_datetime`

After 19:00 America/New_York, run native `bob query` with `date("today")`: it returns tomorrow. `date("now")` and `file.ctime` / `file.mtime` / `file.cday` are also computed in UTC.

Root cause: `src/native/dataview/functions/scalar.rs` `date_from_text` and `src/native/dataview/index.rs` `system_datetime` use UTC, while Dataview uses local time and the native temporal code added by bob-cli-y6.4 (`src/native/dataview/temporal.rs`) already uses the Bob-local configured zone. Fix: route both through the Bob-local zone (honouring BOB_NOW) like temporal.rs, with parity tests.


After 19:00 EST, date("today") filters return tomorrow's tasks.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yn: Native bob query date(\"today\"), date(\"now\"), and file.ctime/mtime/cday use UTC instead of Bob-local time [ready]"]
```
