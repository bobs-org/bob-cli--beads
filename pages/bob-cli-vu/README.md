# Bead: bob-cli-vu — Prompt, pre-filled, before a gesture names an existing task

[Bead Pages](../README.md) / bob-cli-vu

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l7.md) · **Assignee:** `bob-cli-vu.land`
**Created:** 2026-12-08 07:14:19 EST
**Plan:** [202612/prompt\_before\_minting\_task\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/prompt_before_minting_task_ids.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md

<!-- sase:links:end -->

## Description

Ctrl+Shift+B and every other interactive Depends-On, Blocks, and relation gesture stop silently appending a ^block-id to an existing task: they show nav's New block ID stage pre-filled with the ID that would have been minted, ↵ writes it in the same transaction, and Esc cancels the whole gesture with nothing written.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vu.1](bob-cli-vu.1.md) | Planner overrides, mint reports, and the commit callback | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-vu.2](bob-cli-vu.2.md) | Depends-On and Blocks gestures ask first | ✓ closed | medium | 2026-12-08 | 1 | 2 |
| [bob-cli-vu.3](bob-cli-vu.3.md) | Links and Linked-from gestures ask first | ✓ closed | small | 2026-12-08 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vu: Prompt, pre-filled, before a gesture names an existing task [in_progress]"]
    n1["bob-cli-vu.1: Planner overrides, mint reports, and the commit callback [closed]"]
    n2["bob-cli-vu.2: Depends-On and Blocks gestures ask first [closed]"]
    n3["bob-cli-vu.3: Links and Linked-from gestures ask first [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vu.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.1/README.md) | [bob-cli-vu.1](bob-cli-vu.1.md) | 1 |
| [bbugyi200.athena.bob-cli-vu.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.2/README.md) | [bob-cli-vu.2](bob-cli-vu.2.md) | 2 |
| [bbugyi200.athena.bob-cli-vu.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.3/README.md) | [bob-cli-vu.3](bob-cli-vu.3.md) | 2 |
| [bbugyi200.athena.bob-cli-vu.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.land/README.md) | [bob-cli-vu](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cac0be2`](https://github.com/bobs-org/bob-plugins/commit/cac0be2057938abaf1a204901a0bd6eed6714fc4) | feat(navigation-hotkeys): add mint-confirm seam with planner overrides and commit callback | [bob-cli-vu.1](bob-cli-vu.1.md) | 2026-12-08 07:43:45 EST |
| bob-cli | [`aab29d2`](https://github.com/bobs-org/bob-cli/commit/aab29d2a014e5a96c7dc98b5daf3349a2aa3fc7c) | docs(task-dependencies): document mint-confirm for Depends-On and Blocks | [bob-cli-vu.2](bob-cli-vu.2.md) | 2026-12-08 08:31:52 EST |
| bob-plugins | [`bob-plugins@b8ead91`](https://github.com/bobs-org/bob-plugins/commit/b8ead91057723f938a918267e5607425713d1c23) | feat(navigation-hotkeys): prompt before minting ids on Depends-On and Blocks | [bob-cli-vu.2](bob-cli-vu.2.md) | 2026-12-08 08:32:21 EST |
| bob-cli | [`6d80ef6`](https://github.com/bobs-org/bob-cli/commit/6d80ef6ac690af461e586929a4736414b69c8191) | docs(task-relations): prompt before minting relation source ids | [bob-cli-vu.3](bob-cli-vu.3.md) | 2026-12-08 08:52:39 EST |
| bob-plugins | [`bob-plugins@cd663b5`](https://github.com/bobs-org/bob-plugins/commit/cd663b5bb3f74cc9435c4b843380b172c1338232) | feat(navigation-hotkeys): prompt before minting relation source ids | [bob-cli-vu.3](bob-cli-vu.3.md) | 2026-12-08 08:53:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vu.1][1] | need epic context | 1 |
| read-by | [agent:bob-cli-vu.2][2] | Need parent epic DECISIONS and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.2/README.md

<!-- sase:referenced-by:end -->
