# Bead: bob-cli-am — Undirected task relations: a plain link has no direction, a label gives it one

[Bead Pages](../README.md) / bob-cli-am

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.29.linker.w0` · **Assignee:** `bob-cli-am.land`
**Created:** 2026-10-21 10:08:37 EDT · **Closed:** 2026-10-21 12:00:39 EDT
**Plan:** [202610/undirected\_task\_relations.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/undirected_task_relations.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/undirected_task_relations.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/undirected_task_relations.md

<!-- sase:links:end -->

## Description

An unlabelled task relation is one undirected link, shown everywhere as `🪢 links` with no arrow. A labelled relation is a directed statement read from its source. A bare `~~` asks for a label. Every writer, reader, and client (bob-cli, bob-plugins, Bob Mac Capture) applies the same pair rules on the unchanged LINKS / LINKED FROM storage, so a plain re-add never erases a label and a pair is never listed twice.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-am.1](bob-cli-am.1.md) | Relation contract, glossary, and decision record | ✓ closed | medium | 2026-10-21 | 1 | 1 |
| [bob-cli-am.2](bob-cli-am.2.md) | Rust pair model, planner, and reconcile projection | ✓ closed | medium | 2026-10-21 | 1 | 1 |
| [bob-cli-am.3](bob-cli-am.3.md) | Capture grammar, completion, and the label-required reverse link | ✓ closed | medium | 2026-10-21 | 0 | 0 |
| [bob-cli-am.4](bob-cli-am.4.md) | Pair-aware capture writers and sentence-shaped output | ✓ closed | medium | 2026-10-21 | 0 | 0 |
| [bob-cli-am.5](bob-cli-am.5.md) | Obsidian pair planner twin, writers, and relations API v2 | ✓ closed | medium | 2026-10-21 | 0 | 0 |
| [bob-cli-am.6](bob-cli-am.6.md) | One aggregated links block per task in bob-ledger-tools | ✓ closed | medium | 2026-10-21 | 1 | 1 |
| [bob-cli-am.7](bob-cli-am.7.md) | One Links row and one Links stage with a live label sentence | ✓ closed | medium | 2026-10-21 | 0 | 0 |
| [bob-cli-am.8](bob-cli-am.8.md) | Bob Mac Capture pickers, label card, and previews | ✓ closed | medium | 2026-10-21 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-am: Undirected task relations: a plain link has no direction, a label gives it one [closed]"]
    n1["bob-cli-am.1: Relation contract, glossary, and decision record [closed]"]
    n2["bob-cli-am.2: Rust pair model, planner, and reconcile projection [closed]"]
    n3["bob-cli-am.3: Capture grammar, completion, and the label-required reverse link [closed]"]
    n4["bob-cli-am.4: Pair-aware capture writers and sentence-shaped output [closed]"]
    n5["bob-cli-am.5: Obsidian pair planner twin, writers, and relations API v2 [closed]"]
    n6["bob-cli-am.6: One aggregated links block per task in bob-ledger-tools [closed]"]
    n7["bob-cli-am.7: One Links row and one Links stage with a live label sentence [closed]"]
    n8["bob-cli-am.8: Bob Mac Capture pickers, label card, and previews [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n8
    n4 -.-> n8
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-am.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-am.1.md) | [bob-cli-am.1](bob-cli-am.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-am.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-am.2/README.md) | [bob-cli-am.2](bob-cli-am.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-am.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-am.6/README.md) | [bob-cli-am.6](bob-cli-am.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`39e1d48`](https://github.com/bobs-org/bob-cli/commit/39e1d48aa312ce14cc6016abebb83be48a525034) | docs(relations): define pair contract and glossary | [bob-cli-am.1](bob-cli-am.1.md) | 2026-10-21 10:55:36 EDT |
| bob-plugins | [`bob-plugins@0bfae66`](https://github.com/bobs-org/bob-plugins/commit/0bfae664b9d3eebaf4ea6013cc71386ae2590dc6) | feat(ledger-tools): one aggregated links block per task | [bob-cli-am.6](bob-cli-am.6.md) | 2026-10-21 11:26:50 EDT |
| bob-cli | [`dec8f87`](https://github.com/bobs-org/bob-cli/commit/dec8f8798debaf4ee3c3213559bfed6230abc0ca) | feat(relations): add pair planner, projection, and redundant warnings | [bob-cli-am.2](bob-cli-am.2.md) | 2026-10-21 11:35:25 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9w][1] | Review user prompt about replacing ~~ capture syntax; need undirected relations epic context | 1 |
| read-by | [agent:9x][2] | User asked for a research review of the bob-cli-am epic | 1 |
| read-by | [agent:bob-cli-am.6][3] | Need epic scope and design | 2 |
| read-by | [agent:research.2e.cld][4] | Check whether undirected relations epic landed; it affects relation-label design | 1 |
| read-by | [agent:research.2e.final][5] | Verify the low-usage cancellation cited by cld to size relation-label work | 1 |
| read-by | [agent:research.5m.cld][6] | Check whether the undirected-relations epic (capture ~~ grammar changes) is still in flight, since a 'starts after' relation label design must stay compatible with it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.9w.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.9x/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-am.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2e.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2e.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5m.cld/README.md

<!-- sase:referenced-by:end -->
