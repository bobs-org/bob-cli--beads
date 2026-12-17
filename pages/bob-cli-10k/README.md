# Bead: bob-cli-10k — Open the producing agent from a Bob reference and its PDF

[Bead Pages](../README.md) / bob-cli-10k

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.land`
**Created:** 2026-12-17 10:21:29 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_agent_sidecar_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md

<!-- sase:links:end -->

## Description

One click in Obsidian or Highlights opens the synthesis agent's hosted page, with a readable name when no page exists.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10k.1](bob-cli-10k.1.md) | Preserve the producer pair through sync and expose it to readers | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.2](bob-cli-10k.2.md) | Resolve hosted agent pages in SASE and export them to hooks | ✓ closed | medium | 2026-12-17 | 1 | 0 |
| [bob-cli-10k.3](bob-cli-10k.3.md) | Carry the effective producer through every reference creation route | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.4](bob-cli-10k.4.md) | Make the producer a readable, accessible Ref Card byline | ✓ closed | medium | 2026-12-17 | 1 | 0 |
| [bob-cli-10k.5](bob-cli-10k.5.md) | Render the page-one credit and preserve authored link positions | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.6](bob-cli-10k.6.md) | Credit the synthesis lead when the research hook publishes a report | ✓ closed | small | 2026-12-17 | 1 | 0 |
| [bob-cli-10k.7](bob-cli-10k.7.md) | Verify publication through capture and both reading surfaces | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.8](bob-cli-10k.8.md) | Finish the Bob Refs compatibility check and optional Mac interface | ◐ in_progress | medium | 2026-12-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10k: Open the producing agent from a Bob reference and its PDF [in_progress]"]
    n1["bob-cli-10k.1: Preserve the producer pair through sync and expose it to readers [closed]"]
    n2["bob-cli-10k.2: Resolve hosted agent pages in SASE and export them to hooks [closed]"]
    n3["bob-cli-10k.3: Carry the effective producer through every reference creation route [closed]"]
    n4["bob-cli-10k.4: Make the producer a readable, accessible Ref Card byline [closed]"]
    n5["bob-cli-10k.5: Render the page-one credit and preserve authored link positions [closed]"]
    n6["bob-cli-10k.6: Credit the synthesis lead when the research hook publishes a report [closed]"]
    n7["bob-cli-10k.7: Verify publication through capture and both reading surfaces [closed]"]
    n8["bob-cli-10k.8: Finish the Bob Refs compatibility check and optional Mac interface [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n6
    n3 -.-> n5
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.1/README.md) | [bob-cli-10k.1](bob-cli-10k.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.2/README.md) | [bob-cli-10k.2](bob-cli-10k.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-10k.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.3.md) | [bob-cli-10k.3](bob-cli-10k.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.4/README.md) | [bob-cli-10k.4](bob-cli-10k.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-10k.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.5/README.md) | [bob-cli-10k.5](bob-cli-10k.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.6/README.md) | [bob-cli-10k.6](bob-cli-10k.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-10k.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md) | [bob-cli-10k.7](bob-cli-10k.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.8.md) | [bob-cli-10k.8](bob-cli-10k.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.land/README.md) | [bob-cli-10k](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8b9c7ed`](https://github.com/bobs-org/bob-cli/commit/8b9c7ede7a736718d691c07db848b9cb966f42b3) | feat(refs): sync producer attribution and expose it in reads | [bob-cli-10k.1](bob-cli-10k.1.md) | 2026-12-17 11:23:09 EST |
| bob-cli | [`63aef12`](https://github.com/bobs-org/bob-cli/commit/63aef12f4636075e76aa03874930d13896213c21) | feat(ref): credit synthesis agents on bob ref create | [bob-cli-10k.3](bob-cli-10k.3.md) | 2026-12-17 13:43:07 EST |
| bob-cli | [`81c0336`](https://github.com/bobs-org/bob-cli/commit/81c03362722be26304e5b2f04d50ca292b8df957) | feat(highlights): render linked page-one agent credits | [bob-cli-10k.5](bob-cli-10k.5.md) | 2026-12-17 15:05:43 EST |
| bob-cli | [`7fc57ce`](https://github.com/bobs-org/bob-cli/commit/7fc57ce0a903671cba7d60e9c16ea091c852e85e) | test(ref): add producer attribution acceptance harness and docs | [bob-cli-10k.7](bob-cli-10k.7.md) | 2026-12-17 16:15:50 EST |
| bob-mac-capture | [`bob-mac-capture@9362f2b`](https://github.com/bobs-org/bob-mac-capture/commit/9362f2b9a7e83126df7638dd76257a66a1902f44) | feat(refs): surface synthesis-agent attribution from bob ref list | [bob-cli-10k.8](bob-cli-10k.8.md) | 2026-12-17 16:46:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.7][1] | Check parent epic and sibling phase status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->
