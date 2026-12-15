# Bead: bob-cli-1w — Initialize projects from the Admin Center Projects tab

[Bead Pages](../README.md) / bob-cli-1w

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.e` · **Assignee:** `bob-cli-1w.land`
**Created:** 2026-09-03 17:42:11 EDT · **Closed:** 2026-09-04 06:46:14 EDT
**Plan:** [202609/projects\_tab\_init.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/projects_tab_init.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/projects_tab_init.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202609/projects_tab_init.md

<!-- sase:links:end -->

## Description

On the Admin Center Projects sub-tab, `i` initializes the marked or highlighted projects and `I` initializes every enabled project: each gesture plans off-thread via `sase init … --check --json`, shows a preview modal with the exact argv, per-planner rows, warnings, blockers, and full diffs, and on confirm streams exactly one `sase init … --yes` proc into the Procs tab — with an honest "Run in terminal" valve for TTY-only steps.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-1w.1](bob-cli-1w.1.md) | Project selector and structured check output for \`sase init\` | ✓ closed | medium | 2026-09-03 | 0 | 0 |
| [bob-cli-1w.2](bob-cli-1w.2.md) | The i/I gestures, the InitPlanModal preview, and the streaming apply proc | ✓ closed | large | 2026-09-03 | 0 | 0 |
| [bob-cli-1w.3](bob-cli-1w.3.md) | The run-in-terminal valve for TTY-only blockers | ✓ closed | small | 2026-09-03 | 0 | 0 |
| [bob-cli-1w.4](bob-cli-1w.4.md) | Hint line, key help, docs, and PNG snapshot goldens | ✓ closed | medium | 2026-09-03 | 0 | 0 |
| [bob-cli-1w.5](bob-cli-1w.5.md) | End-to-end verification of the init loop | ✓ closed | small | 2026-09-03 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1w: Initialize projects from the Admin Center Projects tab [closed]"]
    n1["bob-cli-1w.1: Project selector and structured check output for `sase init` [closed]"]
    n2["bob-cli-1w.2: The i/I gestures, the InitPlanModal preview, and the streaming apply proc [closed]"]
    n3["bob-cli-1w.3: The run-in-terminal valve for TTY-only blockers [closed]"]
    n4["bob-cli-1w.4: Hint line, key help, docs, and PNG snapshot goldens [closed]"]
    n5["bob-cli-1w.5: End-to-end verification of the init loop [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```
