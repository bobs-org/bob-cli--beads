# Bead: bob-cli-s8.11 — chezmoi: Hammerspoon Gap Time lines and a truthful phi anchor

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.11` · **Size:** medium
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-11-30 17:22:30 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

## Description

menu-bar-gaps: request and parse the [GAPS] token with fallbacks, add Gap Time tooltip and dropdown lines, anchor the phi reminder to bob's last end, and update the README spec.

## Notes

[2026-11-30T22:22:12Z · bob-cli-s8.11] PROPOSED FOLLOW-UP: docs-check fails on docs/reference/mac-capture/capture-panel.md (6010 words, cap 6000) — reproduces on the clean base tree; already tracked by bob-cli-jz and noted on bob-cli-s8.5.

[2026-11-30T22:22:30Z · bob-cli-s8.11] menu-bar-gaps shipped: Hammerspoon requests bob pomodoro --show-stale --worked --last --gaps, falls back on exit 2 through --last then --worked, parses optional [GAPS <m>m <p>%] between WORKED and LAST (unknown tokens still hide), paints Gap time today 6h 00m · 37% tracked in the idle tooltip and dropdown without changing the title, and anchors φ to today's LAST end (app-local plus wake/unlock re-anchor when no last end). Verified chezmoi just test (609 hammerspoon, 11 nvim, 684 bash, 26 python). README Pomodoro menu bar spec and bob-cli docs/gap-time.md Menu bar updated. No --epic-symbol leftovers. docs-check still fails on capture-panel.md 6010/6000 on the clean base tree (bob-cli-jz); recorded as PROPOSED FOLLOW-UP. chezmoi update -a --force belongs on the Mac after this commit lands.

## Dependencies

- **Blocks:** [bob-cli-s8.12](bob-cli-s8.12.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s8.5](bob-cli-s8.5.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.11/README.md) | [bob-cli-s8.11](bob-cli-s8.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f5d2b76`](https://github.com/bobs-org/bob-cli/commit/f5d2b765fa7fe2b4858bd4894fff0e97f079c2ec) | docs(gap-time): document the Hammerspoon Gap Time menu-bar surface | [bob-cli-s8.11](bob-cli-s8.11.md) | 2026-11-30 17:24:02 EST |
| chezmoi | [`chezmoi@8845ddc`](https://github.com/bbugyi200/dotfiles/commit/8845ddc97a35a5a692ac10a94fe9fd67638132d6) | feat(hammerspoon): show Gap Time in the Pomodoro menu bar | [bob-cli-s8.11](bob-cli-s8.11.md) | 2026-11-30 17:25:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.11][1] | Need the phase scope, notes, design file, and DECISIONS | 2 |
| read-by | [agent:bob-cli-s8.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
