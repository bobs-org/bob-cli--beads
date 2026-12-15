# Bead: bob-cli-tr.2 — Redraw the day ribbon and fix Calendar rail labels

[Bead Pages](../README.md) / [bob-cli-tr](README.md) / bob-cli-tr.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jh.md) · **Assignee:** `bob-cli-tr.2` · **Size:** medium
**Created:** 2026-12-03 09:45:49 EST · **Closed:** 2026-12-03 11:05:55 EST
**Plan:** [202612/capture\_gap\_ribbon.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md)

## Description

mac-ribbon: in bob-mac-capture, replace the bead-on-thread ribbon with the channel design. This adds a seamed session fill, in-channel gap labels, rings that yield to labels, an accent open tail, a now marker, an hour axis, and the `Gaps` hero line. A pure, tested CaptureCore planner and a shared timeline label layout drive it. If chosen, the same helper fixes the Calendar rail labels. Review the CI render PNGs before closing.

## Notes

[2026-12-03T16:05:55Z · bob-cli-tr.2--1] Exact-SHA macOS CI passed (run 47139131721, snapshot SHA 11e3b2cc77e72444da9d1d5932d7ad95f1944a8f). Reviewed all 30 day-ribbon render PNGs, including light, dark, high-contrast, and 533-point variants; no clipping, false gaps, overlaps, or out-of-slot labels found. Ribbon commit bc20dd87 is on origin/master. Epic-symbol check found no leftovers.

## Dependencies

- **Blocks:** [bob-cli-tr.3](bob-cli-tr.3.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tr.4](bob-cli-tr.4.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.2.md) | [bob-cli-tr.2](bob-cli-tr.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@bc20dd8`](https://github.com/bobs-org/bob-mac-capture/commit/bc20dd87d057e6a676c63bd714c8f98f583442bd) | feat(agenda): redraw the Gap Time day ribbon and align Calendar rail labels | [bob-cli-tr.2](bob-cli-tr.2.md) | 2026-12-03 10:28:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tr.4][1] | record-design needs to know what ribbon design actually landed | 1 |
| read-by | [agent:bob-cli-tr.land--1][2] | Reread children before epic close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.land.md

<!-- sase:referenced-by:end -->
