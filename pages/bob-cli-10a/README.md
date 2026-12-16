# Bead: bob-cli-10a — Links in bob-rendered PDFs land or print as text

[Bead Pages](../README.md) / bob-cli-10a

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.land`
**Created:** 2026-12-16 16:03:04 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_pdf_local_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md

<!-- sase:links:end -->

## Description

Every clickable link in a PDF that bob renders opens something useful (a vault file, a reference's PDF, a carried copy, or a web URL), anything bob cannot make open prints as plain text with a create-time warning, and bob ref doctor reports the dead links still in the existing library.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10a.1](bob-cli-10a.1.md) | obsidian://bob-ref handler in bob-navigation-hotkeys | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.2](bob-cli-10a.2.md) | Render-time link ladder for vault paths and plain-text fallbacks | ◐ in_progress | medium | 2026-12-16 | 1 | 0 |
| [bob-cli-10a.3](bob-cli-10a.3.md) | Post-render link gate on every bob-rendered PDF | ◐ in_progress | medium | 2026-12-16 | 1 | 0 |
| [bob-cli-10a.4](bob-cli-10a.4.md) | Carry linked files into \_generated/ref-files | ◐ in_progress | medium | 2026-12-16 | 1 | 0 |
| [bob-cli-10a.5](bob-cli-10a.5.md) | Bake obsidian://bob-ref links for references | ◐ in_progress | medium | 2026-12-16 | 1 | 0 |
| [bob-cli-10a.6](bob-cli-10a.6.md) | Link audit row in bob ref doctor | ◐ in_progress | small | 2026-12-16 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10a: Links in bob-rendered PDFs land or print as text [in_progress]"]
    n1["bob-cli-10a.1: obsidian://bob-ref handler in bob-navigation-hotkeys [closed]"]
    n2["bob-cli-10a.2: Render-time link ladder for vault paths and plain-text fallbacks [in_progress]"]
    n3["bob-cli-10a.3: Post-render link gate on every bob-rendered PDF [in_progress]"]
    n4["bob-cli-10a.4: Carry linked files into _generated/ref-files [in_progress]"]
    n5["bob-cli-10a.5: Bake obsidian://bob-ref links for references [in_progress]"]
    n6["bob-cli-10a.6: Link audit row in bob ref doctor [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n5
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.1/README.md) | [bob-cli-10a.1](bob-cli-10a.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.2/README.md) | [bob-cli-10a.2](bob-cli-10a.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-10a.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.3/README.md) | [bob-cli-10a.3](bob-cli-10a.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-10a.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.4/README.md) | [bob-cli-10a.4](bob-cli-10a.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-10a.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.5/README.md) | [bob-cli-10a.5](bob-cli-10a.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-10a.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.6/README.md) | [bob-cli-10a.6](bob-cli-10a.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.land/README.md) | [bob-cli-10a](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@62d37d5`](https://github.com/bobs-org/bob-plugins/commit/62d37d52ffa8ca64e14477fa78d0b11420c00e8c) | feat(refs): add bob-ref PDF protocol handler | [bob-cli-10a.1](bob-cli-10a.1.md) | 2026-12-16 16:15:10 EST |
