# Bead: bob-cli-10s — Link hints (f / F) and background Chrome tabs for Highlights

[Bead Pages](../README.md) / bob-cli-10s

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.land`
**Created:** 2026-12-18 07:58:15 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Description

Pressing f or F while reading a PDF in Highlights displays high-contrast dark keycap link hints over visible PDFKit link annotations without interfering with Hammerspoon or text input, opens chosen targets via foreground/GoTo/inactive Chrome tab transports, and confirms background tabs with a silent Liquid Glass toast.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10s.1](bob-cli-10s.1.md) | Build portable RefsCore link-hints engine and Linux test suite | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10s.2](bob-cli-10s.2.md) | Run Mac coexistence/Chrome spike, add Apple Events entitlements, and extend glass toast primitives | ◐ in_progress | small | 2026-12-18 | 0 | 0 |
| [bob-cli-10s.3](bob-cli-10s.3.md) | Implement Highlights AX/PDFKit viewport reader and tail-append CGEventTap monitor | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10s.4](bob-cli-10s.4.md) | Build link-hints keycap overlay, multi-transport dispatcher, Settings toggle, and AppDelegate wiring | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10s.5](bob-cli-10s.5.md) | Update Mac Capture reference docs and run final docs, CI, and live Mac acceptance verification | ◐ in_progress | small | 2026-12-18 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10s: Link hints (f / F) and background Chrome tabs for Highlights [in_progress]"]
    n1["bob-cli-10s.1: Build portable RefsCore link-hints engine and Linux test suite [in_progress]"]
    n2["bob-cli-10s.2: Run Mac coexistence/Chrome spike, add Apple Events entitlements, and extend glass toast primitives [in_progress]"]
    n3["bob-cli-10s.3: Implement Highlights AX/PDFKit viewport reader and tail-append CGEventTap monitor [in_progress]"]
    n4["bob-cli-10s.4: Build link-hints keycap overlay, multi-transport dispatcher, Settings toggle, and AppDelegate wiring [in_progress]"]
    n5["bob-cli-10s.5: Update Mac Capture reference docs and run final docs, CI, and live Mac acceptance verification [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```
