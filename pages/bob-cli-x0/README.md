# Bead: bob-cli-x0 — Bob Refs ⌘P project/area scope filter (^cmd-p-ref-key)

[Bead Pages](../README.md) / bob-cli-x0

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8y.plan.md) · **Assignee:** `bob-cli-x0.land`
**Created:** 2026-12-11 08:07:56 EST
**Plan:** [202612/refs\_cmd\_p\_scope\_filter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/refs_cmd_p_scope_filter.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md

<!-- sase:links:end -->

## Description

In Bob Refs, ⌘P opens a searchable picker that scopes the reference list to one project, area, or legacy ref collection, including everything filed beneath it, and a bare Return on the preselected "All" row clears an active scope. bob computes every ref's ancestry; the Mac app only filters what bob returned.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-x0.1](bob-cli-x0.1.md) | bob ref rows emit parent\_chain (bob-cli) | ◐ in_progress | small | 2026-12-11 | 1 | 0 |
| [bob-cli-x0.2](bob-cli-x0.2.md) | RefsCore scope filter, ranker seam, and picker state (bob-mac-capture) | ◐ in_progress | medium | 2026-12-11 | 1 | 1 |
| [bob-cli-x0.3](bob-cli-x0.3.md) | ⌘P picker card, scope token, and panel lifecycle (bob-mac-capture) | ◐ in_progress | medium | 2026-12-11 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x0: Bob Refs ⌘P project/area scope filter (^cmd-p-ref-key) [in_progress]"]
    n1["bob-cli-x0.1: bob ref rows emit parent_chain (bob-cli) [in_progress]"]
    n2["bob-cli-x0.2: RefsCore scope filter, ranker seam, and picker state (bob-mac-capture) [in_progress]"]
    n3["bob-cli-x0.3: ⌘P picker card, scope token, and panel lifecycle (bob-mac-capture) [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.1/README.md) | [bob-cli-x0.1](bob-cli-x0.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-x0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x0.2.md) | [bob-cli-x0.2](bob-cli-x0.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-x0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.3/README.md) | [bob-cli-x0.3](bob-cli-x0.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-x0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.land/README.md) | [bob-cli-x0](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@442fb6a`](https://github.com/bobs-org/bob-mac-capture/commit/442fb6a01d733e631a1bbf5c9b6f6a94f0b62438) | feat(refs): add project scoped filtering | [bob-cli-x0.2](bob-cli-x0.2.md) | 2026-12-11 08:45:12 EST |
