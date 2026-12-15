# Bead: bob-cli-ym — Native bob query rejects Dataview date/duration literals: date(2026-12-14), dur(1 day), date(today)

[Bead Pages](../README.md) / bob-cli-ym

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** medium
**Created:** 2026-12-15 09:05:58 EST

## Description

Proposed by bob-cli-y6.4 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-y6 land agent. Pre-existing; not caused by bob-cli-y6.

---

\## Bug

- **Location:** `src/native/dataview lexer/parser (date(...)/dur(...) literal arguments)`

Run native `bob query` (src/native/dataview) with Dataview literal forms that Dataview 0.5.68 parses as literals (its `dateField`/`durationField` grammar plus DATE_SHORTHANDS):

- `date(2026-12-14)` silently evaluates `2026-12-14` as arithmetic and returns null.
- `date(2026-12-14T19:15)` and `dur(1 day)` fail to parse.
- `date(today)` / `date(now)` shorthands return null.

Root cause: the native lexer has no date/duration literal token inside `date(...)`/`dur(...)`; only quoted strings work. Found by the y6.4 (dql-datetime) worker while making `YYYY-MM-DDTHH:MM` values real DateTimes; out of that phase's scope.


Queries copied from Dataview silently return null or fail to parse under bob query.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ym: Native bob query rejects Dataview date/duration literals: date(2026-12-14), dur(1 day), date(today) [ready]"]
```
