# Bead: bob-cli-10s.3 — Implement Highlights AX/PDFKit viewport reader and tail-append CGEventTap monitor

[Bead Pages](../README.md) / [bob-cli-10s](README.md) / bob-cli-10s.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.3` · **Size:** medium
**Created:** 2026-12-18 07:58:16 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Description

reader-tap: build HighlightsLinkHintsReader (fail-closed two-layer focus guard, bounded 16-entry PDFDocument LRU cache, background PDFKit prewarm, commit-time freshness revalidator, AXScrollBar fallback) and HighlightsLinkHintsKeyMonitor (Highlights-frontmost tail-append CGEventTap) with unit tests behind protocol seams.

## Dependencies

- **Depends on:** [bob-cli-10s.1](bob-cli-10s.1.md) ◐ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10s.4](bob-cli-10s.4.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10s.3/README.md) | [bob-cli-10s.3](bob-cli-10s.3.md) | 0 |
