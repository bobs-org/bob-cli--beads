# Bead: bob-cli-s8.9 — bob-plugins: Stats Dash coverage and gaps tiles, span bars, Gap time panels, and overview opt-in

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.9` · **Size:** large
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-12-01 03:27:59 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:765b1b14dd6f6a5a4b0d5ee6 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

stats-dash-gap-time: render the ratio and minutes tiles, a span-bar focus chart, a pinned-day Gap time panel with ribbon and repair list, gap-size and hour-profile window panels, and opt Bryan's overview in.

## Notes

[2026-12-01T08:27:59Z · bob-cli-s8.9] Verified Stats Dash Gap Time on this workspace.

bob-plugins: coverage (green/up, pooled) and gaps (gray/down, median) tiles; clock-blind span bars (day-span height, tracked solid below, gap bare above; missing dens hatch); Gap time family (ranked day gaps, today-only copy fills via copyChips.copy, size buckets, 24-hour heatmap, parent-window top_gaps); D..D worked-clock drill-down with view-local cache; ribbon tick updates open-gap minutes from as_of only. Span tick/live-record methods live on DayRibbonMixin so isolated ribbon tests keep the shared timer. Fragments stay ≤1000 lines; 238-plugin-stats-block.js stayed 990; 350-exports.js stayed 1000 via 351-exports-stats-span.js. Generated main.js with npm run build.

Checks: bob-plugins npm test (build --check, docs inventory, 10718 unit pass / 5 skip, 30 perf pass); npm run docs:check; preview Chromium span matrix plus PNG file:explicit:765b1b14dd6f6a5a4b0d5ee6. bob-cli just docs-check for docs/stats.md and docs/gap-time.md Obsidian sections. Unknown stats.overview ids tolerated (exit 0); chezmoi opted overview in as [worked, gaps, coverage, done]. Deployed with bob plugins sync --no-pull (not -F). sase bead epic-symbols bob-cli-s8.9 is empty.

No Rust/CLI/schema/memory edits. Parent epic bob-cli-s8 left open.

## References

- file:explicit:765b1b14dd6f6a5a4b0d5ee6

## Dependencies

- **Blocks:** [bob-cli-s8.12](bob-cli-s8.12.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s8.8](bob-cli-s8.8.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.9.md) | [bob-cli-s8.9](bob-cli-s8.9.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`010db0c`](https://github.com/bobs-org/bob-cli/commit/010db0c797d9615428c95537cf3fa50104d51ceb) | docs(stats): document Gap Time span family in Obsidian Stats | [bob-cli-s8.9](bob-cli-s8.9.md) | 2026-12-01 03:29:40 EST |
| bob-plugins | [`bob-plugins@243c4f3`](https://github.com/bobs-org/bob-plugins/commit/243c4f3d95a4571d4449dc9639503d59fb1d7408) | feat(stats): add Gap Time coverage, gaps tiles, and span bars | [bob-cli-s8.9](bob-cli-s8.9.md) | 2026-12-01 03:30:47 EST |
| chezmoi | [`chezmoi@fa5f43a`](https://github.com/bbugyi200/dotfiles/commit/fa5f43afcbe733045af4e670e5f8b3994a108c41) | feat(bob): opt Stats overview into gaps and coverage tiles | [bob-cli-s8.9](bob-cli-s8.9.md) | 2026-12-01 03:31:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
