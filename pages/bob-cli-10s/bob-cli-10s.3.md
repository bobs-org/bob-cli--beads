# Bead: bob-cli-10s.3 — Implement Highlights AX/PDFKit viewport reader and tail-append CGEventTap monitor

[Bead Pages](../README.md) / [bob-cli-10s](README.md) / bob-cli-10s.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.3` · **Size:** medium
**Created:** 2026-12-18 07:58:16 EST · **Closed:** 2026-12-18 12:30:15 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Description

reader-tap: build HighlightsLinkHintsReader (fail-closed two-layer focus guard, bounded 16-entry PDFDocument LRU cache, background PDFKit prewarm, commit-time freshness revalidator, AXScrollBar fallback) and HighlightsLinkHintsKeyMonitor (Highlights-frontmost tail-append CGEventTap) with unit tests behind protocol seams.

## Notes

[2026-12-18T17:30:15Z · bob-cli-10s.3--1] Verified macOS 26 CI on macos-ci-check (https://github.com/bobs-org/bob-mac-capture/actions/runs/50343060580, snapshot SHA d4dc3e3986b6aeddb7b502be5a12a83277d2aff1, base SHA d0f46d7269c7857da8edb9b55c2f40a2e1dac7a8) and origin/master push CI (https://github.com/bobs-org/bob-mac-capture/actions/runs/50342955842, exact commit SHA d0f46d7269c7857da8edb9b55c2f40a2e1dac7a8). All required macOS 26 SwiftPM steps passed: Check scripts, Show toolchain, Lint Swift formatting, Build, Test (4 HighlightsLinkHintsKeyMonitorTests + 7 HighlightsLinkHintsReaderTests + All tests passed), Upload render fixtures, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall. No --epic-symbol entries remain.

## Dependencies

- **Depends on:** [bob-cli-10s.1](bob-cli-10s.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10s.4](bob-cli-10s.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.3.md) | [bob-cli-10s.3](bob-cli-10s.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@d0f46d7`](https://github.com/bobs-org/bob-mac-capture/commit/d0f46d7269c7857da8edb9b55c2f40a2e1dac7a8) | feat(refs): add Highlights AX/PDFKit reader and link-hints key monitor | [bob-cli-10s.3](bob-cli-10s.3.md) | 2026-12-18 11:52:43 EST |
