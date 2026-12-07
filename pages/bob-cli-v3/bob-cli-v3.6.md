# Bead: bob-cli-v3.6 — Bob Mac Capture needs-note count on the idle ribbon

[Bead Pages](../README.md) / [bob-cli-v3](README.md) / bob-cli-v3.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.6` · **Size:** small
**Created:** 2026-12-06 13:55:53 EST · **Closed:** 2026-12-06 16:40:28 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

## Description

mac-flag: decode the additive empty_count and show a quiet needs-note count beside the noted count on the idle day ribbon, gated by the exact-SHA macOS CI run.

## Notes

[2026-12-06T21:40:28Z · bob-cli-v3.6--1] macOS CI green on exact SHA c78846bc09f8bc766f977fe6dcbd9072d2ef50ce (run 47702432943, macOS 26 SwiftPM: build/test/lint/smoke all ok). Changed CaptureAgendaDaySpan.swift (decodeIfPresent empty_count default 0; totalsText + settledTotalsRuns append needs-note), CaptureAgendaDayRibbonView.swift (settledHero orange needs-note, never red), CaptureAgendaDayRibbonTests.swift (3 new tests + fixture agenda-day-ribbon-needs-note.json). Older bob without empty_count renders unchanged. No epic-symbol leftovers.

## Dependencies

- **Depends on:** [bob-cli-v3.1](bob-cli-v3.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v3.7](bob-cli-v3.7.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-v3.6.md) | [bob-cli-v3.6](bob-cli-v3.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@c688111`](https://github.com/bobs-org/bob-mac-capture/commit/c688111e8a2a432d34d73a059b04b3a4cf36dd52) | feat(mac-capture): show needs-note count on the idle day ribbon | [bob-cli-v3.6](bob-cli-v3.6.md) | 2026-12-06 16:11:51 EST |
