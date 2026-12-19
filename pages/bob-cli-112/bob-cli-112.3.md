# Bead: bob-cli-112.3 — bob-navigation-hotkeys \]t/\]T walk, toast, and 5-family selector

[Bead Pages](../README.md) / [bob-cli-112](README.md) / bob-cli-112.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9u.plan.md) · **Assignee:** `bob-cli-112.3` · **Size:** medium
**Created:** 2026-12-19 06:49:48 EST · **Closed:** 2026-12-19 09:02:17 EST
**Plan:** [202612/today\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk.md)

## Description

today-walk-nav-and-selector: implement 5-tier origin and anchor-gap planning, Pomodoro-hue toast, runtime mixin, 4 commands, [[ s t w n b ]] selector (walkMode v8), and TW7-TW15 tests.

## Notes

[2026-12-19T14:02:17Z · bob-cli-112.3] Implemented today-walk-nav-and-selector: 5-tier origin + anchor-gap planners (running_entry + dive), Pomodoro-hue toast, runtime mixin, 4 commands, [[ s t w n b ]] selector with walkMode v8, and TW7-TW15 tests (41 pass). Verified: npm run build, npm run validate, full test:unit 13070 tests 0 fail; touched suites (bracket-mode-indicator/repeat, period-links, group-links, lane/bank-walk, ledger today-walk/walker-footer) all green. Two full-suite flakes (cargo ETIMEDOUT, perf CPU budgets under load 11) pass in isolation. No memory edits: glossary updates belong to phase 112.4.

## Dependencies

- **Depends on:** [bob-cli-112.1](bob-cli-112.1.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [bob-cli-112.2](bob-cli-112.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-112.4](bob-cli-112.4.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-112.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.3/README.md) | [bob-cli-112.3](bob-cli-112.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ef7b447`](https://github.com/bobs-org/bob-plugins/commit/ef7b44721d260f168da404bb1afc9ad7884c4b64) | feat(nav-hotkeys): add \]t/\]T Today walk, Pomodoro-hue toast, and 5-family selector | [bob-cli-112.3](bob-cli-112.3.md) | 2026-12-19 09:03:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-112.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-112.4][2] | Check notes from Phase 3 | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.4/README.md

<!-- sase:referenced-by:end -->
