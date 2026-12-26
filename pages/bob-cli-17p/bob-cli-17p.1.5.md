# Bead: bob-cli-17p.1.5 — Prove it with five open tabs

[Bead Pages](../README.md) / [bob-cli-17p.1](bob-cli-17p.1.md) / bob-cli-17p.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-17p.plan.md) · **Assignee:** `bob-cli-17p.1.5` · **Size:** medium
**Created:** 2026-12-26 08:05:01 EST · **Closed:** 2026-12-26 13:07:23 EST
**Plan:** [202612/review\_walk\_landing\_speed\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md)

## Description

landing-proof: add count tests with five open tabs, an in-memory landing timer, and a real Obsidian before-and-after run on athena.

## Notes

[2026-12-26T18:06:34Z · bob-cli-17p.1.5] MEASURED on host athena (Obsidian 1.16.2, scratch copy of the vault with 9,547 notes, five open tabs, load about 11-21 on 64 cores). Two runs per build in the order before, after, after, before, with 10 landings each, so 20 landings per build. Before is fb6fde07; after is the finished build.

| Per landing | Before: median / worst | After: median / worst |
| --- | --- | --- |
| Roll notice to next note | 3.01 s / 3.84 s | 0.51 s / 0.73 s |
| Key to next note | 3.13 s / 4.06 s | 0.67 s / 0.89 s |
| bob processes started | 14 / 15 | 4 / 6 |
| Shown editor updates | 138 / 146 | 54 / 63 |
| Hidden editor updates | 476 / 516 | 96 / 116 |
| Hidden Reading view repaints | 15 / 17 | 2 / 2 |

VERDICT: the worst landing meets the target (under 1 s). The median misses it (under 0.5 s) by about 0.01 s: the two runs gave 0.531 s and 0.509 s. The follow-up below names the largest remaining cost.

Raw results and CPU profile digest: file:explicit:b64de53c9d76c661279916fa. Decision record: decisions:walk-landings-take-half-a-second.

FOR mac-rollout: this phase ships bob-navigation-hotkeys 2.138.0. After Obsidian restarts with it, reviewWalk is API v4 and reviewWalk.timings() returns the recent landings, so the Mac can be measured without the profiler. The timer waits for the cursor to settle, so it can read slightly later than the profiler.

[2026-12-26T18:06:42Z · bob-cli-17p.1.5] PROPOSED FOLLOW-UP: Get the median review walk landing under 0.5 s by not rebuilding vault-wide freshness before the next note shows — the median was 0.51 s on athena. The largest remaining cost is one full freshness rebuild per landing (freshnessEnsureMemo -> freshnessMemoDrainToCurrent), about 143 of 577 busy ms. The opening note forces it through noteReadyEnsureSnapshot: about 88 ms from its home card (homeCardReadyFor) and about 51 ms from its Ready headings (noteReadyHeadingEntryForPath). Showing the last counts and refreshing after the landing should remove it from the wait. Measure with scripts/obsidian-perf.cjs --landings 10. Evidence: file:explicit:b64de53c9d76c661279916fa.

[2026-12-26T18:06:50Z · bob-cli-17p.1.5] PROPOSED FOLLOW-UP: Stop task mark refreshes from updating hidden editors during a review walk landing — about 96 hidden editor updates per landing remain. refreshTaskTagMarkEditors alone costs about 52 ms per landing; it dispatches to every open editor and does not go through the burst lanes that hold other refreshes.

[2026-12-26T18:06:57Z · bob-cli-17p.1.5] PROPOSED FOLLOW-UP: Already tracked, no new bead needed — the test:perf check "synthetic editor updates fit CPU budgets (typing vs cursor)" fails on a clean checkout too (2 of 2 clean runs, 1 of 2 with this change); see bob-cli-w5. A unit test also timed out once on a cold cargo build and passed 17/17 after prebuilding; see bob-cli-10f.

[2026-12-26T18:07:05Z · bob-cli-17p.1.5] PROPOSED FOLLOW-UP: Fix the sase_artifact skill, which documents -n for the label of "sase artifact create" — the CLI takes -l/--label.

[2026-12-26T18:07:23Z · bob-cli-17p.1.5] Verified: the landing timer (reviewWalk API v4, timings()), the five-tab count test, and the profiler landings mode are in place with docs and a decision record. Seven deliberate breaks each fail their own count assertion. On athena with a 9,547-note scratch vault, the next note appears 0.51 s (median) and 0.73 s (worst) after the roll notice, down from 3.01 s and 3.84 s. The worst case meets the target; the median misses 0.5 s by about 0.01 s, and a PROPOSED FOLLOW-UP names the cause. On the latest upstream: test:unit 14,941 pass, 0 fail, 9 skipped; docs:check and validate pass. test:perf has one failure that a clean checkout also shows (bob-cli-w5). bob-navigation-hotkeys 2.138.0 is synced to the apollo vault.

## Dependencies

- **Depends on:** [bob-cli-17p.1.1](bob-cli-17p.1.1.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [bob-cli-17p.1.2](bob-cli-17p.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [bob-cli-17p.1.3](bob-cli-17p.1.3.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [bob-cli-17p.1.4](bob-cli-17p.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-17p.1.6](bob-cli-17p.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-17p.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.5/README.md) | [bob-cli-17p.1.5](bob-cli-17p.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d345828`](https://github.com/bobs-org/bob-cli/commit/d345828deb2eb1ca3f3336043023af1f72ab575f) | docs(memory): record the review walk's half-second landing target | [bob-cli-17p.1.5](bob-cli-17p.1.5.md) | 2026-12-26 13:08:41 EST |
| bob-plugins | [`bob-plugins@491bbb1`](https://github.com/bobs-org/bob-plugins/commit/491bbb1bd89cbb15cf8f0875febbebf2d544ced8) | feat(bob-navigation-hotkeys): time each review walk landing | [bob-cli-17p.1.5](bob-cli-17p.1.5.md) | 2026-12-26 13:09:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17p.1.5][1] | Re-check notes and state before recording results | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.5/README.md

<!-- sase:referenced-by:end -->
