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
| [bob-cli-x0.1](bob-cli-x0.1.md) | bob ref rows emit parent\_chain (bob-cli) | ✓ closed | small | 2026-12-11 | 1 | 2 |
| [bob-cli-x0.2](bob-cli-x0.2.md) | RefsCore scope filter, ranker seam, and picker state (bob-mac-capture) | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [bob-cli-x0.3](bob-cli-x0.3.md) | ⌘P picker card, scope token, and panel lifecycle (bob-mac-capture) | ◐ in_progress | medium | 2026-12-11 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x0: Bob Refs ⌘P project/area scope filter (^cmd-p-ref-key) [in_progress]"]
    n1["bob-cli-x0.1: bob ref rows emit parent_chain (bob-cli) [closed]"]
    n2["bob-cli-x0.2: RefsCore scope filter, ranker seam, and picker state (bob-mac-capture) [closed]"]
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
| [bbugyi200.apollo.bob-cli-x0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.1/README.md) | [bob-cli-x0.1](bob-cli-x0.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-x0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x0.2.md) | [bob-cli-x0.2](bob-cli-x0.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-x0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x0.3.md) | [bob-cli-x0.3](bob-cli-x0.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-x0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.land/README.md) | [bob-cli-x0](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`df172de`](https://github.com/bobs-org/bob-cli/commit/df172ded7bd9fc60deafd7e86c5f83e2e88f5a2f) | feat(ref): emit parent ancestry on library rows | [bob-cli-x0.1](bob-cli-x0.1.md) | 2026-12-11 08:27:48 EST |
| bob-mac-capture | [`bob-mac-capture@442fb6a`](https://github.com/bobs-org/bob-mac-capture/commit/442fb6a01d733e631a1bbf5c9b6f6a94f0b62438) | feat(refs): add project scoped filtering | [bob-cli-x0.2](bob-cli-x0.2.md) | 2026-12-11 08:45:12 EST |
| bob-cli | [`7c59e5d`](https://github.com/bobs-org/bob-cli/commit/7c59e5dde2fb4c371d3451db3c6410ead72b6803) | feat(ref): walk parent\_chain from the frontmatter parent | [bob-cli-x0.1](bob-cli-x0.1.md) | 2026-12-11 09:34:34 EST |
| bob-cli | [`a680503`](https://github.com/bobs-org/bob-cli/commit/a6805039e7c86279706cbdb2f8096fc9759ed273) | docs(memory): name the ⌘P scope filter in glossary:ref-panel | [bob-cli-x0.3](bob-cli-x0.3.md) | 2026-12-11 11:53:35 EST |
| bob-mac-capture | [`bob-mac-capture@0638793`](https://github.com/bobs-org/bob-mac-capture/commit/063879300a7ac14e21087dd0c6ba1c87a27b4011) | feat(refs): add the ⌘P scope filter card, token, and panel lifecycle | [bob-cli-x0.3](bob-cli-x0.3.md) | 2026-12-11 11:54:08 EST |
