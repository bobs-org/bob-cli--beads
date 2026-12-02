# Bead: bob-cli-sr.5 — Grammar 41: %c becomes line-owned

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.5` · **Size:** large
**Created:** 2026-12-01 12:12:52 EST · **Closed:** 2026-12-02 02:32:54 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-line-owned: the one `feat(capture)!` break. `%c` gets content scope; each physical line owns at most one clip site; marker-only bullets become slots. Child sites anchor under their own line, and the shared snapshot and per-site clip plans keep one read and atomic rollback. Adds per-site `clips[]` and capture-parse `anchor`, keeps every context that accepts `%c` today working, and bumps grammar to 41.

## Notes

[2026-12-02T07:33:23Z · bob-cli-sr.5.1.land] Phase closeout verification: epic bob-cli-sr.5.1 delivered the line-owned %c cutover remainder — %c content scope, one site per physical line, slots, child anchors under their own lines, single live/history snapshot with per-site plans and atomic rollback, per-site clips[] and capture-parse anchors, every grammar-40 context still accepted, grammar revision 41. Notebook child-line duplication fixed with CLI/parser/planning regressions; help and capture docs completed; full just check green (lib 8710, CLI 4525) and docs-check lint clean (glossary drift pre-existing). Epic symbols clean for both epic and phase; no symvision recipe in this repo. Outer epic bob-cli-sr and phases 6-14 untouched.

## Dependencies

- **Depends on:** [bob-cli-sr.1](bob-cli-sr.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.10](bob-cli-sr.10.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.11](bob-cli-sr.11.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.2](bob-cli-sr.2.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.3](bob-cli-sr.3.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.6](bob-cli-sr.6.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.7](bob-cli-sr.7.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.8](bob-cli-sr.8.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.9](bob-cli-sr.9.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) | [bob-cli-sr.5](bob-cli-sr.5.md) | 0 |
