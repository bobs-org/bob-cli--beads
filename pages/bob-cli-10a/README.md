# Bead: bob-cli-10a — Links in bob-rendered PDFs land or print as text

[Bead Pages](../README.md) / bob-cli-10a

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.land`
**Created:** 2026-12-16 16:03:04 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

## Description

Every clickable link in a PDF that bob renders opens something useful (a vault file, a reference's PDF, a carried copy, or a web URL), anything bob cannot make open prints as plain text with a create-time warning, and bob ref doctor reports the dead links still in the existing library.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10a.1](bob-cli-10a.1.md) | obsidian://bob-ref handler in bob-navigation-hotkeys | ◐ in_progress | small | 2026-12-16 | 0 | 0 |
| [bob-cli-10a.2](bob-cli-10a.2.md) | Render-time link ladder for vault paths and plain-text fallbacks | ◐ in_progress | medium | 2026-12-16 | 0 | 0 |
| [bob-cli-10a.3](bob-cli-10a.3.md) | Post-render link gate on every bob-rendered PDF | ◐ in_progress | medium | 2026-12-16 | 0 | 0 |
| [bob-cli-10a.4](bob-cli-10a.4.md) | Carry linked files into \_generated/ref-files | ◐ in_progress | medium | 2026-12-16 | 0 | 0 |
| [bob-cli-10a.5](bob-cli-10a.5.md) | Bake obsidian://bob-ref links for references | ◐ in_progress | medium | 2026-12-16 | 0 | 0 |
| [bob-cli-10a.6](bob-cli-10a.6.md) | Link audit row in bob ref doctor | ◐ in_progress | small | 2026-12-16 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10a: Links in bob-rendered PDFs land or print as text [in_progress]"]
    n1["bob-cli-10a.1: obsidian://bob-ref handler in bob-navigation-hotkeys [in_progress]"]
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
