# Bead: bob-cli-13p — Show and guard unfinished TODOs in Bob tasks

[Bead Pages](../README.md) / bob-cli-13p

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.land`
**Created:** 2026-12-22 16:25:54 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_todos_2.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md

<!-- sase:links:end -->

## Description

A task that still has TODOs looks unfinished wherever Bryan sees it, every link to it says how many TODOs it has, and Bob asks before it adds the agent tag to it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-13p.1](bob-cli-13p.1.md) | Find and count a task's TODOs in bob | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.10](bob-cli-13p.10.md) | Tell the agent about TODOs that were left in | ✓ closed | small | 2026-12-22 | 1 | 0 |
| [bob-cli-13p.11](bob-cli-13p.11.md) | Prove the whole flow and publish the guide | ✓ closed | medium | 2026-12-22 | 1 | 2 |
| [bob-cli-13p.2](bob-cli-13p.2.md) | Ask before capture arms a task with TODOs | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.3](bob-cli-13p.3.md) | Guard splits and explicit reopens in bob | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.4](bob-cli-13p.4.md) | Highlight TODOs and count them on the task line | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.5](bob-cli-13p.5.md) | Show the TODO count on every task link | ✓ closed | medium | 2026-12-22 | 1 | 2 |
| [bob-cli-13p.6](bob-cli-13p.6.md) | Ask before Obsidian arms a task with TODOs | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.7](bob-cli-13p.7.md) | Warn when Obsidian turns tagged text into a task | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.8](bob-cli-13p.8.md) | Warn on explicit Obsidian reopens | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.9](bob-cli-13p.9.md) | Ask before Mac Capture arms a task with TODOs | ✓ closed | medium | 2026-12-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13p: Show and guard unfinished TODOs in Bob tasks [in_progress]"]
    n1["bob-cli-13p.1: Find and count a task's TODOs in bob [closed]"]
    n2["bob-cli-13p.10: Tell the agent about TODOs that were left in [closed]"]
    n3["bob-cli-13p.11: Prove the whole flow and publish the guide [closed]"]
    n4["bob-cli-13p.2: Ask before capture arms a task with TODOs [closed]"]
    n5["bob-cli-13p.3: Guard splits and explicit reopens in bob [closed]"]
    n6["bob-cli-13p.4: Highlight TODOs and count them on the task line [closed]"]
    n7["bob-cli-13p.5: Show the TODO count on every task link [closed]"]
    n8["bob-cli-13p.6: Ask before Obsidian arms a task with TODOs [closed]"]
    n9["bob-cli-13p.7: Warn when Obsidian turns tagged text into a task [closed]"]
    n10["bob-cli-13p.8: Warn on explicit Obsidian reopens [closed]"]
    n11["bob-cli-13p.9: Ask before Mac Capture arms a task with TODOs [closed]"]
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

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.1/README.md) | [bob-cli-13p.1](bob-cli-13p.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.10/README.md) | [bob-cli-13p.10](bob-cli-13p.10.md) | 0 |
| [bbugyi200.apollo.bob-cli-13p.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md) | [bob-cli-13p.11](bob-cli-13p.11.md) | 2 |
| [bbugyi200.apollo.bob-cli-13p.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md) | [bob-cli-13p.2](bob-cli-13p.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.3/README.md) | [bob-cli-13p.3](bob-cli-13p.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.4/README.md) | [bob-cli-13p.4](bob-cli-13p.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md) | [bob-cli-13p.5](bob-cli-13p.5.md) | 2 |
| [bbugyi200.apollo.bob-cli-13p.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md) | [bob-cli-13p.6](bob-cli-13p.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.7/README.md) | [bob-cli-13p.7](bob-cli-13p.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md) | [bob-cli-13p.8](bob-cli-13p.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13p.9.md) | [bob-cli-13p.9](bob-cli-13p.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) | [bob-cli-13p](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d28bf06`](https://github.com/bobs-org/bob-cli/commit/d28bf06f25c0870e2f17e8e66db9a29f4df75b07) | feat(agents): count a task's unfinished TODOs in requests | [bob-cli-13p.1](bob-cli-13p.1.md) | 2026-12-22 17:56:58 EST |
| bob-plugins | [`bob-plugins@0561a9c`](https://github.com/bobs-org/bob-plugins/commit/0561a9c960cfa95600bb4a48fc194fafc7930716) | feat(bob-ledger-tools): highlight task TODOs and count them on the task line | [bob-cli-13p.4](bob-cli-13p.4.md) | 2026-12-22 19:17:41 EST |
| bob-cli | [`a60a625`](https://github.com/bobs-org/bob-cli/commit/a60a625724a5c4e5f8f862e9d8ba2c2ae7d93cdf) | docs(task-links): define the TODO pill that follows a task link | [bob-cli-13p.5](bob-cli-13p.5.md) | 2026-12-22 21:37:52 EST |
| bob-plugins | [`bob-plugins@994abc4`](https://github.com/bobs-org/bob-plugins/commit/994abc4dc1f59220e5393d4c86b1fcf6e4d22937) | feat(ledger-tools): show the TODO count on every link to a task | [bob-cli-13p.5](bob-cli-13p.5.md) | 2026-12-22 21:38:44 EST |
| bob-cli | [`2633133`](https://github.com/bobs-org/bob-cli/commit/2633133b0a24b504ae54157dc3beef7778f82fd6) | feat(capture)!: ask before arming a task that has TODOs | [bob-cli-13p.2](bob-cli-13p.2.md) | 2026-12-22 21:45:58 EST |
| bob-plugins | [`bob-plugins@8d758df`](https://github.com/bobs-org/bob-plugins/commit/8d758df88817dfd327b4ce52857148f5243aaddc) | feat(task-card): ask before arming a task that has TODOs | [bob-cli-13p.6](bob-cli-13p.6.md) | 2026-12-22 23:55:47 EST |
| bob-mac-capture | [`bob-mac-capture@35aa318`](https://github.com/bobs-org/bob-mac-capture/commit/35aa318b2c53bfbea8f9ff767dcc75a771c1fca5) | feat(capture): ask before arming a task that has TODOs | [bob-cli-13p.9](bob-cli-13p.9.md) | 2026-12-23 01:04:15 EST |
| bob-plugins | [`bob-plugins@8fee66d`](https://github.com/bobs-org/bob-plugins/commit/8fee66db87c983b6cb5224b9b3ab07c9e725b683) | feat(tasks): ask before tagged text becomes a live agent task | [bob-cli-13p.7](bob-cli-13p.7.md) | 2026-12-23 01:20:43 EST |
| bob-cli | [`f5a6132`](https://github.com/bobs-org/bob-cli/commit/f5a61323080c44c2c070e60004de4eb17db76a26) | feat(tasks)!: ask before a split or reopen arms a task that has TODOs | [bob-cli-13p.3](bob-cli-13p.3.md) | 2026-12-23 01:57:03 EST |
| bob-plugins | [`bob-plugins@80edc3b`](https://github.com/bobs-org/bob-plugins/commit/80edc3bb1c559cff2dcbb343cec856a92ef57112) | feat(tasks): ask before reopening an agent task with TODOs | [bob-cli-13p.8](bob-cli-13p.8.md) | 2026-12-23 02:59:15 EST |
| bob-cli | [`b3e1142`](https://github.com/bobs-org/bob-cli/commit/b3e11428b8daad6c177aa4023489b5d746f205b9) | docs(tasks): show how to finish a task before handing it to an agent | [bob-cli-13p.11](bob-cli-13p.11.md) | 2026-12-23 04:06:20 EST |
| bob-plugins | [`bob-plugins@a9692fd`](https://github.com/bobs-org/bob-plugins/commit/a9692fd8fe5053db12bad69fab2e4634b5c9a234) | fix(tasks): ask before reopening a cancelled agent project with TODOs | [bob-cli-13p.11](bob-cli-13p.11.md) | 2026-12-23 04:07:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.2][1] | Epic context for phase 2 | 1 |
| read-by | [agent:bob-cli-13p.3][2] | Epic context and sibling notes | 1 |
| read-by | [agent:bob-cli-13p.4][3] | Epic notes | 1 |
| read-by | [agent:bob-cli-13p.5][4] | Need epic context and notes | 2 |
| read-by | [agent:bob-cli-13p.6][5] | Need epic notes and sibling phases | 1 |
| read-by | [agent:bob-cli-13p.8][6] | Need epic notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md

<!-- sase:referenced-by:end -->
