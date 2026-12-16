# Bead: bob-cli-109 — Took card: closing a planned task records its past Pomodoro

[Bead Pages](../README.md) / bob-cli-109

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.land`
**Created:** 2026-12-16 15:56:06 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

## Description

Closing a task whose Task Link is planned under one of today's untimed Pomodoro placeholders (Obsidian Ctrl+Enter, or `!note:id` + Return in Mac capture) asks "How long did it take?" before anything is written, and one keystroke records a correctly typed, correctly timed past Pomodoro holding only that task's link. The link never again lands in an unrelated closed session, and every other close behaves exactly as it does today.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-109.1](bob-cli-109.1.md) | bob-cli identity-scoped past record engine | ◐ in_progress | large | 2026-12-16 | 0 | 0 |
| [bob-cli-109.2](bob-cli-109.2.md) | bob capture -T/--took answer flag | ◐ in_progress | medium | 2026-12-16 | 0 | 0 |
| [bob-cli-109.3](bob-cli-109.3.md) | past\_record dry-run offer table | ◐ in_progress | medium | 2026-12-16 | 0 | 0 |
| [bob-cli-109.4](bob-cli-109.4.md) | bob-ledger-tools Took card component | ◐ in_progress | medium | 2026-12-16 | 0 | 0 |
| [bob-cli-109.5](bob-cli-109.5.md) | task-status-cycler Ctrl+Enter integration | ◐ in_progress | large | 2026-12-16 | 0 | 0 |
| [bob-cli-109.6](bob-cli-109.6.md) | Bob Mac Capture Took step | ◐ in_progress | large | 2026-12-16 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-109: Took card: closing a planned task records its past Pomodoro [in_progress]"]
    n1["bob-cli-109.1: bob-cli identity-scoped past record engine [in_progress]"]
    n2["bob-cli-109.2: bob capture -T/--took answer flag [in_progress]"]
    n3["bob-cli-109.3: past_record dry-run offer table [in_progress]"]
    n4["bob-cli-109.4: bob-ledger-tools Took card component [in_progress]"]
    n5["bob-cli-109.5: task-status-cycler Ctrl+Enter integration [in_progress]"]
    n6["bob-cli-109.6: Bob Mac Capture Took step [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
```
