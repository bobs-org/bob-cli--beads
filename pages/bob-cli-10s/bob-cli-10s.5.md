# Bead: bob-cli-10s.5 — Update Mac Capture reference docs and run final docs, CI, and live Mac acceptance verification

[Bead Pages](../README.md) / [bob-cli-10s](README.md) / bob-cli-10s.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.5` · **Size:** small
**Created:** 2026-12-18 07:58:17 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Description

docs-and-accept: update keyboard, refs, permissions, and settings docs in bob-mac-capture, pass just docs-check and just check-scripts, verify exact-SHA macOS CI via Scripts/macos-ci-check, and run the live Mac acceptance matrix on Highlights.

## Notes

[2026-12-18T20:38:00Z · bob-cli-10s.5] Docs updated in bob-mac-capture (docs/keyboard.md, docs/refs.md, docs/permissions.md, docs/settings.md; bob-docs word counts 5890, 5737, 1312, 2908 <= 6000 cap). Verified: just docs-check PASS (lint, generated drift, strict Zensical, 296 pages/101344 lychee OK, 146 search smoke, tutorial, CLI media, 449 passed/1 skipped pytest); just check-scripts PASS (79/79); just portable-check on athena PASS (3562 executed, 1 skipped, 0 failures); Mac scratch bundle.sh + typecheck-tests.sh PASS (4/4 targets + Info.plist + Apple Events entitlement, scratch dir removed). Live Mac read-only checks on macOS 26.5 (25F71): paperclip_readme.pdf Page 5 has 5 HTTP(S) Link + 4 Highlight annotations; live Highlights AXScrollArea/AXSharedDocumentContainer exposes 2 visible AXPage / 21 total without activating or disturbing foreground kitty. Interactive GUI checks requiring Bryan's signed installed bundle (just install) — visual keycaps over yellow highlights on paperclip_readme.pdf Page 5, foreground Search/Notes typing, two-page spread/multi-monitor coordinates, Ctrl-O return after f on GoTo, and burst F Chrome tabs (noting Chrome 159 activation already recorded on bob-cli-10s.2/.4) — could not be driven interactively in this unattended run. Staging ./Scripts/macos-ci-check via sase monitor start before closing.

## Dependencies

- **Depends on:** [bob-cli-10s.4](bob-cli-10s.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.5.md) | [bob-cli-10s.5](bob-cli-10s.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@8670935`](https://github.com/bobs-org/bob-mac-capture/commit/8670935d3f28588d7207b1566333220efe7723e9) | docs(refs): document Highlights link hints in Mac Capture | [bob-cli-10s.5](bob-cli-10s.5.md) | 2026-12-18 15:44:30 EST |
