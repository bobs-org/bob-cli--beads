# Bead: bob-cli-sd — Closing labels that move dependents

[Bead Pages](../README.md) / bob-cli-sd

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.land`
**Created:** 2026-11-30 13:04:36 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

Let a configured cancel or complete relation label hand the source task's open dependents to the target before the source closes, record every move on the closed source as a frozen MOVED line, and enable it for superseded by, implemented by, and verified by.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sd.1](bob-cli-sd.1.md) | Docs contract and shared vectors for moving closes | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sd.10](bob-cli-sd.10.md) | Enable moving labels in chezmoi and verify end to end | ◐ in_progress | small | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.2](bob-cli-sd.2.md) | Long-form close labels in Rust config and label surfaces | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sd.3](bob-cli-sd.3.md) | MOVED managed line in Rust grammar and registry | ◐ in_progress | medium | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.4](bob-cli-sd.4.md) | Shared dependent-move planner extracted from task merge | ◐ in_progress | large | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.5](bob-cli-sd.5.md) | Capture composes moving closes before cancel and complete | ◐ in_progress | large | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.6](bob-cli-sd.6.md) | bob task relate explicit relation gesture command | ◐ in_progress | large | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.7](bob-cli-sd.7.md) | Mac Capture presents moving closes | ◐ in_progress | small | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.8](bob-cli-sd.8.md) | MOVED line across Obsidian recognisers and chips | ◐ in_progress | medium | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.9](bob-cli-sd.9.md) | Obsidian config, cue, and bob task relate delegation | ◐ in_progress | large | 2026-11-30 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sd: Closing labels that move dependents [in_progress]"]
    n1["bob-cli-sd.1: Docs contract and shared vectors for moving closes [closed]"]
    n2["bob-cli-sd.10: Enable moving labels in chezmoi and verify end to end [in_progress]"]
    n3["bob-cli-sd.2: Long-form close labels in Rust config and label surfaces [closed]"]
    n4["bob-cli-sd.3: MOVED managed line in Rust grammar and registry [in_progress]"]
    n5["bob-cli-sd.4: Shared dependent-move planner extracted from task merge [in_progress]"]
    n6["bob-cli-sd.5: Capture composes moving closes before cancel and complete [in_progress]"]
    n7["bob-cli-sd.6: bob task relate explicit relation gesture command [in_progress]"]
    n8["bob-cli-sd.7: Mac Capture presents moving closes [in_progress]"]
    n9["bob-cli-sd.8: MOVED line across Obsidian recognisers and chips [in_progress]"]
    n10["bob-cli-sd.9: Obsidian config, cue, and bob task relate delegation [in_progress]"]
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
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n9
    n3 -.-> n6
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n2
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n2
    n7 -.-> n10
    n8 -.-> n2
    n9 -.-> n2
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.1/README.md) | [bob-cli-sd.1](bob-cli-sd.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.10/README.md) | [bob-cli-sd.10](bob-cli-sd.10.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.2/README.md) | [bob-cli-sd.2](bob-cli-sd.2.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.3/README.md) | [bob-cli-sd.3](bob-cli-sd.3.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.4/README.md) | [bob-cli-sd.4](bob-cli-sd.4.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5/README.md) | [bob-cli-sd.5](bob-cli-sd.5.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.6/README.md) | [bob-cli-sd.6](bob-cli-sd.6.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.7/README.md) | [bob-cli-sd.7](bob-cli-sd.7.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.8/README.md) | [bob-cli-sd.8](bob-cli-sd.8.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9/README.md) | [bob-cli-sd.9](bob-cli-sd.9.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.land/README.md) | [bob-cli-sd](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`aeb79b8`](https://github.com/bobs-org/bob-cli/commit/aeb79b84426fb041505d55967a164ab279191846) | docs(relations): contract closing labels that move dependents | [bob-cli-sd.1](bob-cli-sd.1.md) | 2026-11-30 13:28:38 EST |
| bob-cli | [`aad4cf3`](https://github.com/bobs-org/bob-cli/commit/aad4cf3bf158e998fa13872ef286d51b4166f8fa) | feat(relations): support dependent-moving close labels | [bob-cli-sd.2](bob-cli-sd.2.md) | 2026-11-30 13:59:19 EST |
