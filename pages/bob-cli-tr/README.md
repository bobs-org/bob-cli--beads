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
| [bob-cli-tr.2](bob-cli-tr.2.md) | Redraw the day ribbon and fix Calendar rail labels | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tr.3](bob-cli-tr.3.md) | Paint the start-now projection | ◐ in_progress | medium | 2026-12-03 | 1 | 2 |
| [bob-cli-tr.4](bob-cli-tr.4.md) | Shared Gap Time docs and the decision record | ◐ in_progress | small | 2026-12-03 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tr: Capture panel Gap Time ribbon redesign with the start-now gap cost [in_progress]"]
    n1["bob-cli-tr.1: bob emits day_span.start_now [closed]"]
    n2["bob-cli-tr.2: Redraw the day ribbon and fix Calendar rail labels [closed]"]
    n3["bob-cli-tr.3: Paint the start-now projection [in_progress]"]
    n4["bob-cli-tr.4: Shared Gap Time docs and the decision record [in_progress]"]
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
| [bbugyi200.athena.bob-cli-tr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.2.md) | [bob-cli-tr.2](bob-cli-tr.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.3.md) | [bob-cli-tr.3](bob-cli-tr.3.md) | 2 |
| [bbugyi200.athena.bob-cli-tr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.4/README.md) | [bob-cli-tr.4](bob-cli-tr.4.md) | 0 |
| [bbugyi200.athena.bob-cli-tr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.land/README.md) | [bob-cli-tr](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@bc20dd8`](https://github.com/bobs-org/bob-mac-capture/commit/bc20dd87d057e6a676c63bd714c8f98f583442bd) | feat(agenda): redraw the Gap Time day ribbon and align Calendar rail labels | [bob-cli-tr.2](bob-cli-tr.2.md) | 2026-12-03 10:28:44 EST |
| bob-cli | [`93ffd7a`](https://github.com/bobs-org/bob-cli/commit/93ffd7ad392bbc6be48ef32f58853bca6c2335cc) | feat(capture): emit day\_span.start\_now projection for bare = starts | [bob-cli-tr.1](bob-cli-tr.1.md) | 2026-12-03 10:45:22 EST |
| bob-mac-capture | [`bob-mac-capture@2cf367d`](https://github.com/bobs-org/bob-mac-capture/commit/2cf367df99f10ad7625d07fb1e9e9b3f8ae8b6d8) | feat(mac-capture): show Bob start-now gap cost | [bob-cli-tr.3](bob-cli-tr.3.md) | 2026-12-03 11:31:18 EST |
| bob-mac-capture | [`bob-mac-capture@1dad917`](https://github.com/bobs-org/bob-mac-capture/commit/1dad917cf3df8c18a0d8fa6a5b861fbf5071522f) | test(capture): add generated start-now agenda fixture | [bob-cli-tr.3](bob-cli-tr.3.md) | 2026-12-03 12:16:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tr.1][1] | Need epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.1/README.md

<!-- sase:referenced-by:end -->
