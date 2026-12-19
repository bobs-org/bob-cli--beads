# Bead: bob-cli-10y — Flagged bank row groups

[Bead Pages](../README.md) / bob-cli-10y

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9s.plan.md) · **Assignee:** `bob-cli-10y.land`
**Created:** 2026-12-18 20:44:18 EST
**Plan:** [202612/flagged\_bank\_row\_groups.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/flagged_bank_row_groups.md)

## Description

Mark one or more bank rows across the bank month editor and Category Card, flag them in one atomic guarded `bob bank flag` write into an unstamped `NEW` morning-review task with bidirectional `|⚑` wikilinks, and derive resolved flag state at read time with zero rewrites back to `bank/YYYY-MM.md`.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10y.1](bob-cli-10y.1.md) | Bank flag grammar, read-time task resolution, and import guard | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10y.2](bob-cli-10y.2.md) | Atomic bob bank flag writer and CLI command | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10y.3](bob-cli-10y.3.md) | Session mark basket, Bank Flag Card, and live flag chips | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10y.4](bob-cli-10y.4.md) | Category Card marking, api.bank v3 Alt+F delegation, and bank cards | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10y.5](bob-cli-10y.5.md) | Documentation, accepted memory updates, and end-to-end verification | ◐ in_progress | small | 2026-12-18 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10y: Flagged bank row groups [in_progress]"]
    n1["bob-cli-10y.1: Bank flag grammar, read-time task resolution, and import guard [in_progress]"]
    n2["bob-cli-10y.2: Atomic bob bank flag writer and CLI command [in_progress]"]
    n3["bob-cli-10y.3: Session mark basket, Bank Flag Card, and live flag chips [in_progress]"]
    n4["bob-cli-10y.4: Category Card marking, api.bank v3 Alt+F delegation, and bank cards [in_progress]"]
    n5["bob-cli-10y.5: Documentation, accepted memory updates, and end-to-end verification [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n5
    n3 -.-> n4
    n4 -.-> n5
```
