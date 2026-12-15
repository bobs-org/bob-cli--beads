# Bead: bob-cli-14 — Free the @@ global destination from the header line and teach it to absorb

[Bead Pages](../README.md) / bob-cli-14

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0cv](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0cv.md) · **Assignee:** `bob-cli-14.land`
**Created:** 2026-08-24 15:03:21 EDT · **Closed:** 2026-08-24 15:05:44 EDT
**Plan:** [202608/capture\_global\_destination\_anywhere.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_global_destination_anywhere.md)

## Description

A `@@route` / `@@route+block-id` global destination declaration can be typed on any line of any capture item instead of only on a header line, and typing a bare `@@` inside an item that already carries a `@file` reference moves that reference onto the `@@` and deletes the original, so a draft can never end up with a shadowed local marker or two competing declarations.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-14.1](bob-cli-14.1.md) | Position-free @@ declarations in the capture grammar | ✓ closed | medium | 2026-08-24 | 1 | 0 |
| [bob-cli-14.2](bob-cli-14.2.md) | bob capture-rewrite and the bare @@ absorption rule | ✓ closed | medium | 2026-08-24 | 0 | 0 |
| [bob-cli-14.3](bob-cli-14.3.md) | Mac capture panel absorbs @@ as you type | ✓ closed | medium | 2026-08-24 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14: Free the @@ global destination from the header line and teach it to absorb [closed]"]
    n1["bob-cli-14.1: Position-free @@ declarations in the capture grammar [closed]"]
    n2["bob-cli-14.2: bob capture-rewrite and the bare @@ absorption rule [closed]"]
    n3["bob-cli-14.3: Mac capture panel absorbs @@ as you type [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-14.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-14.1/README.md) | [bob-cli-14.1](bob-cli-14.1.md) | 0 |
| [bbugyi200.athena.bob-cli-14.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-14.3/README.md) | [bob-cli-14.3](bob-cli-14.3.md) | 0 |
| [bbugyi200.athena.bob-cli-14.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-14.land/README.md) | [bob-cli-14](README.md) | 0 |
