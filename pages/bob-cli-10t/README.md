# Bead: bob-cli-10t — Automatic task type expansion in Obsidian Task Card Type stage

[Bead Pages](../README.md) / bob-cli-10t

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9q.plan.md) · **Assignee:** `bob-cli-10t.land`
**Created:** 2026-12-18 14:10:21 EST
**Plan:** [202612/obsidian\_task\_type\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_task_type_expansion.md)

## Description

Obsidian's Task Card Type stage expands configured task-type accelerators and unique configured-type prefixes cleanly in 0 ms using Bob's catalog rules, while preserving Enter as the explicit commit gate before writing [type:: ...] and relocating live Pomodoro Task Links.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10t.1](bob-cli-10t.1.md) | Shared Rust type-expansion helpers and vectors | ✓ closed | small | 2026-12-18 | 1 | 1 |
| [bob-cli-10t.2](bob-cli-10t.2.md) | Ledger Tools JS mirror, persisted cache, and api.themes helpers | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [bob-cli-10t.3](bob-cli-10t.3.md) | Task Card Type-stage expansion, ranking, polish, and docs | ✓ closed | medium | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10t: Automatic task type expansion in Obsidian Task Card Type stage [in_progress]"]
    n1["bob-cli-10t.1: Shared Rust type-expansion helpers and vectors [closed]"]
    n2["bob-cli-10t.2: Ledger Tools JS mirror, persisted cache, and api.themes helpers [closed]"]
    n3["bob-cli-10t.3: Task Card Type-stage expansion, ranking, polish, and docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10t.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10t.1/README.md) | [bob-cli-10t.1](bob-cli-10t.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-10t.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10t.2/README.md) | [bob-cli-10t.2](bob-cli-10t.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-10t.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10t.3/README.md) | [bob-cli-10t.3](bob-cli-10t.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-10t.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10t.land/README.md) | [bob-cli-10t](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1766b7f`](https://github.com/bobs-org/bob-cli/commit/1766b7f74086fb77930432de940d4a136b20c18b) | refactor(capture): share configured type expansion helpers | [bob-cli-10t.1](bob-cli-10t.1.md) | 2026-12-18 14:24:52 EST |
| bob-plugins | [`bob-plugins@7ec3d31`](https://github.com/bobs-org/bob-plugins/commit/7ec3d3112e2cf51569603a419b7368649ce0fbbe) | feat(ledger-tools): mirror type expansion, persist themes report, and expose api.themes helpers | [bob-cli-10t.2](bob-cli-10t.2.md) | 2026-12-18 14:47:17 EST |
| bob-plugins | [`bob-plugins@37abe68`](https://github.com/bobs-org/bob-plugins/commit/37abe688d26188e58fed7628d413459fc6056947) | feat(navigation-hotkeys): expand Task Card Type-stage with rewrite ranking | [bob-cli-10t.3](bob-cli-10t.3.md) | 2026-12-18 15:43:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10t.2][1] | Check parent epic state and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10t.2/README.md

<!-- sase:referenced-by:end -->
