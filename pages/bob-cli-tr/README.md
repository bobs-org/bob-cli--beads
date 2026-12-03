# Bead: bob-cli-tr — Capture panel Gap Time ribbon redesign with the start-now gap cost

[Bead Pages](../README.md) / bob-cli-tr

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jh.md) · **Assignee:** `bob-cli-tr.land`
**Created:** 2026-12-03 09:45:49 EST
**Plan:** [202612/capture\_gap\_ribbon.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_gap_ribbon.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md

<!-- sase:links:end -->

## Description

The idle capture panel's day ribbon renders cleanly at every width and in both appearances. It makes today's total Gap Time its clearest number. While a gap is open, it shows exactly how much Gap Time a bare `=` started right now would add. Bob computes that number with the start writer's own rules.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tr.1](bob-cli-tr.1.md) | bob emits day\_span.start\_now | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tr.2](bob-cli-tr.2.md) | Redraw the day ribbon and fix Calendar rail labels | ✓ closed | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tr.3](bob-cli-tr.3.md) | Paint the start-now projection | ✓ closed | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tr.4](bob-cli-tr.4.md) | Shared Gap Time docs and the decision record | ✓ closed | small | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tr: Capture panel Gap Time ribbon redesign with the start-now gap cost [in_progress]"]
    n1["bob-cli-tr.1: bob emits day_span.start_now [closed]"]
    n2["bob-cli-tr.2: Redraw the day ribbon and fix Calendar rail labels [closed]"]
    n3["bob-cli-tr.3: Paint the start-now projection [closed]"]
    n4["bob-cli-tr.4: Shared Gap Time docs and the decision record [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.1/README.md) | [bob-cli-tr.1](bob-cli-tr.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.2.md) | [bob-cli-tr.2](bob-cli-tr.2.md) | 0 |
| [bbugyi200.athena.bob-cli-tr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.3.md) | [bob-cli-tr.3](bob-cli-tr.3.md) | 0 |
| [bbugyi200.athena.bob-cli-tr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.4/README.md) | [bob-cli-tr.4](bob-cli-tr.4.md) | 1 |
| [bbugyi200.athena.bob-cli-tr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.land/README.md) | [bob-cli-tr](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`93ffd7a`](https://github.com/bobs-org/bob-cli/commit/93ffd7ad392bbc6be48ef32f58853bca6c2335cc) | feat(capture): emit day\_span.start\_now projection for bare = starts | [bob-cli-tr.1](bob-cli-tr.1.md) | 2026-12-03 10:45:22 EST |
| bob-cli | [`c37870e`](https://github.com/bobs-org/bob-cli/commit/c37870e7bf058695724feb06c1a39d95101f818a) | docs(gap-time): record the channel ribbon and start-now decision | [bob-cli-tr.4](bob-cli-tr.4.md) | 2026-12-03 14:09:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tr.1][1] | Need epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.1/README.md

<!-- sase:referenced-by:end -->
