# Bead: bob-cli-15n — Show task TODOs as you type in Mac Capture

[Bead Pages](../README.md) / bob-cli-15n

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15e.w0--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15e.w0.md) · **Assignee:** `bob-cli-15n.land`
**Created:** 2026-12-23 22:33:20 EST
**Plan:** [202612/capture\_live\_todo\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_live_todo_marks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_live_todo_marks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_live_todo_marks.md

<!-- sase:links:end -->

## Description

The draft and live preview match the idle agenda's TODO styling, each previewed task shows its own accurate count, and the Mac preview settles within 150 ms at p95 without changing editing or capture behavior.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-15n.1](bob-cli-15n.1.md) | Map task TODOs to the exact draft in capture-parse | ✓ closed | medium | 2026-12-23 | 1 | 1 |
| [bob-cli-15n.2](bob-cli-15n.2.md) | Mark new task rows and final task diffs in capture previews | ✓ closed | medium | 2026-12-23 | 1 | 1 |
| [bob-cli-15n.3](bob-cli-15n.3.md) | Paint both surfaces in Mac Capture and verify the experience | ◐ in_progress | medium | 2026-12-23 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15n: Show task TODOs as you type in Mac Capture [in_progress]"]
    n1["bob-cli-15n.1: Map task TODOs to the exact draft in capture-parse [closed]"]
    n2["bob-cli-15n.2: Mark new task rows and final task diffs in capture previews [closed]"]
    n3["bob-cli-15n.3: Paint both surfaces in Mac Capture and verify the experience [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15n.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.1/README.md) | [bob-cli-15n.1](bob-cli-15n.1.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.2/README.md) | [bob-cli-15n.2](bob-cli-15n.2.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.3.md) | [bob-cli-15n.3](bob-cli-15n.3.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.land/README.md) | [bob-cli-15n](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3806235`](https://github.com/bobs-org/bob-cli/commit/380623569e3dcd7b8bbc17ef5e7f3f51e0c7b921) | feat(capture): mark unfinished TODOs in capture results | [bob-cli-15n.2](bob-cli-15n.2.md) | 2026-12-24 00:33:02 EST |
| bob-cli | [`d3f6c2a`](https://github.com/bobs-org/bob-cli/commit/d3f6c2a63c779db0594f0681fa4a6f0b575062a8) | feat(capture): mark a draft's TODOs in capture-parse | [bob-cli-15n.1](bob-cli-15n.1.md) | 2026-12-24 05:27:11 EST |
| bob-mac-capture | [`bob-mac-capture@97f4347`](https://github.com/bobs-org/bob-mac-capture/commit/97f43478e2aac65d7aef817a74580a1e5c34f82f) | feat(capture): paint task TODOs in the draft and its preview | [bob-cli-15n.3](bob-cli-15n.3.md) | 2026-12-24 08:07:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15n.1][1] | Need epic decisions | 1 |
| read-by | [agent:bob-cli-15n.2][2] | Need the epic decisions and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.2/README.md

<!-- sase:referenced-by:end -->
