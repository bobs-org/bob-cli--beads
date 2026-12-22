# Bead: bob-cli-13p — Show and guard unfinished TODOs in Bob tasks

[Bead Pages](../README.md) / bob-cli-13p

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.land`
**Created:** 2026-12-22 16:25:54 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

A task that still has TODOs looks unfinished wherever Bryan sees it, every link to it says how many TODOs it has, and Bob asks before it adds the agent tag to it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-13p.1](bob-cli-13p.1.md) | Find and count a task's TODOs in bob | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.10](bob-cli-13p.10.md) | Tell the agent about TODOs that were left in | ◐ in_progress | small | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.11](bob-cli-13p.11.md) | Prove the whole flow and publish the guide | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.2](bob-cli-13p.2.md) | Ask before capture arms a task with TODOs | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.3](bob-cli-13p.3.md) | Guard splits and explicit reopens in bob | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.4](bob-cli-13p.4.md) | Highlight TODOs and count them on the task line | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.5](bob-cli-13p.5.md) | Show the TODO count on every task link | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.6](bob-cli-13p.6.md) | Ask before Obsidian arms a task with TODOs | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.7](bob-cli-13p.7.md) | Warn when Obsidian turns tagged text into a task | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.8](bob-cli-13p.8.md) | Warn on explicit Obsidian reopens | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13p.9](bob-cli-13p.9.md) | Ask before Mac Capture arms a task with TODOs | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13p: Show and guard unfinished TODOs in Bob tasks [in_progress]"]
    n1["bob-cli-13p.1: Find and count a task's TODOs in bob [in_progress]"]
    n2["bob-cli-13p.10: Tell the agent about TODOs that were left in [in_progress]"]
    n3["bob-cli-13p.11: Prove the whole flow and publish the guide [in_progress]"]
    n4["bob-cli-13p.2: Ask before capture arms a task with TODOs [in_progress]"]
    n5["bob-cli-13p.3: Guard splits and explicit reopens in bob [in_progress]"]
    n6["bob-cli-13p.4: Highlight TODOs and count them on the task line [in_progress]"]
    n7["bob-cli-13p.5: Show the TODO count on every task link [in_progress]"]
    n8["bob-cli-13p.6: Ask before Obsidian arms a task with TODOs [in_progress]"]
    n9["bob-cli-13p.7: Warn when Obsidian turns tagged text into a task [in_progress]"]
    n10["bob-cli-13p.8: Warn on explicit Obsidian reopens [in_progress]"]
    n11["bob-cli-13p.9: Ask before Mac Capture arms a task with TODOs [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n1 -.-> n2
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n3
    n4 -.-> n5
    n4 -.-> n8
    n4 -.-> n11
    n5 -.-> n10
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n10
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n3
    n11 -.-> n3
```
