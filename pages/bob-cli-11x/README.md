# Bead: bob-cli-11x — Same-capture dependencies with &- and &^id

[Bead Pages](../README.md) / bob-cli-11x

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.land`
**Created:** 2026-12-21 08:39:34 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

## Description

One bulk capture can wire dependencies and relations between the tasks it creates: `&-` for the previous task and `&^id` for a named task in either direction. Mac Capture gets a draft-aware `In this capture` picker. Errors fail closed with teaching messages, previews show the final state, and the vault format stays unchanged.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11x.1](bob-cli-11x.1.md) | Fail closed on list-bullet directive errors | ◐ in_progress | small | 2026-12-21 | 0 | 0 |
| [bob-cli-11x.2](bob-cli-11x.2.md) | Born-together correctness and graph caching | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [bob-cli-11x.3](bob-cli-11x.3.md) | Draft-local tokens, blank-line ^id, and draft diagnostics | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [bob-cli-11x.4](bob-cli-11x.4.md) | Execute backward draft edges | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [bob-cli-11x.5](bob-cli-11x.5.md) | Draft-aware capture-complete | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [bob-cli-11x.6](bob-cli-11x.6.md) | Forward draft edges, link deferral, and user docs | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [bob-cli-11x.7](bob-cli-11x.7.md) | Mac In this capture picker, single-undo splice, spans, previews | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [bob-cli-11x.8](bob-cli-11x.8.md) | Project-note bullet dependency parity | ◐ in_progress | large | 2026-12-21 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11x: Same-capture dependencies with &- and &^id [in_progress]"]
    n1["bob-cli-11x.1: Fail closed on list-bullet directive errors [in_progress]"]
    n2["bob-cli-11x.2: Born-together correctness and graph caching [in_progress]"]
    n3["bob-cli-11x.3: Draft-local tokens, blank-line ^id, and draft diagnostics [in_progress]"]
    n4["bob-cli-11x.4: Execute backward draft edges [in_progress]"]
    n5["bob-cli-11x.5: Draft-aware capture-complete [in_progress]"]
    n6["bob-cli-11x.6: Forward draft edges, link deferral, and user docs [in_progress]"]
    n7["bob-cli-11x.7: Mac In this capture picker, single-undo splice, spans, previews [in_progress]"]
    n8["bob-cli-11x.8: Project-note bullet dependency parity [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n7
    n5 -.-> n8
    n6 -.-> n7
    n6 -.-> n8
```
