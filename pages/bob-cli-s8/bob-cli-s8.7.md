# Bead: bob-cli-s8.7 — bob-plugins: Day Strip GAPS fact, live day ribbon, and click-to-copy fills

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.7` · **Size:** large
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-11-30 19:55:18 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:0e044f3d0e225e90f430477e | attached via sase artifact create --bead |
| related | file:explicit:4a3708c4a5669c3d6fb8c947 | attached via sase artifact create --bead |
| related | file:explicit:d57ea43fc7e635a93e7f3a93 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

day-strip-ribbon: add the sixth GAPS fact with its open-gap hint and a shared day-ribbon renderer lane with a minute now tick, tooltips, keyboard access, copy-on-click fills, a toggle, and updated height budgets.

## Notes

[2026-12-01T00:54:42Z · bob-cli-s8.7] PROPOSED FOLLOW-UP: just check is blocked by a pre-existing clippy deny error unrelated to this phase: unused import std::collections::BTreeSet in src/native/task_dependencies/moved_tests.rs:11 (file untouched by this phase; git status clean for src/, crates/, tests/). The 1059 clippy warnings are likewise pre-existing. Evidence: /tmp/cli-check.log.

[2026-12-01T00:54:49Z · bob-cli-s8.7] PROPOSED FOLLOW-UP: preview matrix screenshot-day case shows 2 roots at 410px (want at least 3) in light and dark; proven identical on the clean base via a HEAD worktree run (f7a78928, /tmp/preview-base.log). Environmental font-metric difference, not a ribbon regression.

[2026-12-01T00:54:55Z · bob-cli-s8.7] PROPOSED FOLLOW-UP: just docs-check word-budget failures in git-ignored generated docs (docs/reference/mac-capture/capture-panel.md, protocol.md) and in tracked-but-untouched docs/reference/json-outputs.md (byte-identical to HEAD) are pre-existing; this phase's edited docs (stats.md, gap-time.md, configuration.md, plugins docs/bob-ledger-tools.md) all pass their budgets.

[2026-12-01T00:55:02Z · bob-cli-s8.7] PROPOSED FOLLOW-UP: cargo test single flake native::capture_pomodoros_agenda::tests::september_shaped_vault_finishes_fast (407ms under 16-thread load) passes in isolation (0.10s); unrelated timing-sensitive perf assertion, untouched by this docs-and-plugin phase. See /tmp/cli-test.log.

[2026-12-01T00:55:18Z · bob-cli-s8.7] Implemented day-strip-ribbon: sixth GAPS fact with today-only open-gap hint, shared day-ribbon renderer lane, minute live clock, and Toggle Day ribbon plus stats.day_ribbon (default true). Plugin: new 239-plugin-day-ribbon-model/render/tick fragments plus 239-plugin-day-strip-observe split (registry stays under 1000 lines), GAPS wired through model/render/registry/plan-host with day_span v1-only selection, copy via bob-chips with clipboard fallback, ledger-line navigation with 1-based to 0-based conversion, keyboard walk with selection restore, dedup covering fills/live/toggle/lanes/warnings, single 60s timer with visibility/teardown/midnight handling, styles, 16 new ribbon tests, day-span fixtures and gaps metrics, preview matrix at 360/410/540/700/900 light/dark plus forced-colors and reduced-motion with explicit ribbon (46px) and hint (10px) budgets. bob-cli docs: Day strip contract and budgets in docs/stats.md, stats.day_ribbon row in docs/reference/configuration.md (trimmed neighbors to hold the 6000-word cap), Obsidian subsection in docs/gap-time.md. Gates: npm run build and build:check green; 133 day-strip+ribbon and 175 stats/period/badge unit tests green; plugin docs:check green for all touched files; bob-cli docs-check green for all touched files; cargo test lib 8490 passed with one load-flaky perf test that passes alone; just check remains blocked by a pre-existing clippy deny error in untouched moved_tests.rs (noted separately). Deployment: bob plugins sync exit 0 (2 copied), vault main.js verified to carry the ribbon. Preview: 500 cells, only failure is screenshot-day 2-roots-at-410px in both themes, proven identical on clean HEAD worktree (environmental). Artifacts: file:explicit:0e044f3d0e225e90f430477e (540px light), file:explicit:4a3708c4a5669c3d6fb8c947 (540px dark), file:explicit:d57ea43fc7e635a93e7f3a93 (matrix report). Reusable contract for period-strip-when and stats-dash-gap-time: dayRibbonBuild(report, day, {localToday, fetchedAt}) pure selection plus dayRibbonRenderNode(doc, ribbon, view, {openStats, openLedgerLine, copyText, copyApi, themeHueFor}, record, liveMinute) painter with the copy-deck tooltips, role=img keyboard protocol, and dayRibbonDedupKey paint key. Memory handoff for the gap-time-memory phase: shipped six facts with GAPS, ribbon on by default via config plus session toggle, clock advances only the live edge from bob as_of with settled totals authoritative, Worked still excludes off-clock time while Gap Time counts it as tracked; glossary:day-strip five-fact sentence and glossary:off-clock-pomodoro facts-leave-it-out sentence need those corrections.

## Dependencies

- **Depends on:** [bob-cli-s8.4](bob-cli-s8.4.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.8](bob-cli-s8.8.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.7.md) | [bob-cli-s8.7](bob-cli-s8.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`82d39c1`](https://github.com/bobs-org/bob-cli/commit/82d39c103eacc29aee10e51c945aadb70dc46ce5) | docs(stats): Day Strip GAPS fact, shared ribbon contract and budgets, day\_ribbon config, Gap Time Obsidian surface | [bob-cli-s8.7](bob-cli-s8.7.md) | 2026-11-30 19:57:15 EST |
| bob-plugins | [`bob-plugins@f488a4c`](https://github.com/bobs-org/bob-plugins/commit/f488a4c8ad6d4b8543e7762b773bf9daa7d34d68) | feat(day-strip): GAPS fact, shared day ribbon with live clock and copy fills, day\_ribbon toggle | [bob-cli-s8.7](bob-cli-s8.7.md) | 2026-11-30 19:58:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
