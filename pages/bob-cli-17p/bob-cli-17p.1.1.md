# Bead: bob-cli-17p.1.1 — Hold background refreshes until the walk lands

[Bead Pages](../README.md) / [bob-cli-17p.1](bob-cli-17p.1.md) / bob-cli-17p.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-17p.plan.md) · **Assignee:** `bob-cli-17p.1.1` · **Size:** medium
**Created:** 2026-12-26 08:05:00 EST · **Closed:** 2026-12-26 08:41:41 EST
**Plan:** [202612/review\_walk\_landing\_speed\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md)

## Description

landing-hold: add a bounded refresh hold to bob-ledger-tools, take it from every walk landing and answer, and keep the review walk locked until its landing finishes.

## Notes

[2026-12-26T13:41:15Z · bob-cli-17p.1.1] HANDOFF for cheap-repaints and landing-proof: 240c scheduleRefresh now hands a card refresh whose 100 ms timer was already pending to the burst coordinator when a hold or burst began meanwhile; keep that when editing 240c. landOnWalkEntry results carry openedNote: true for another note. PRE/POST checklist answers take the same hold and landing token as advanceReviewWalkAfterAnswer. openMarkdownFileWithLeafReuse moved from 480 to 475-leaf-switch-guard.js because 480 was at 1,000 lines.

[2026-12-26T13:41:24Z · bob-cli-17p.1.1] PROPOSED FOLLOW-UP: test-ledger-tools-task-tags.cjs times out on a cold bob-cli build — "the fallback fixture matches bob-cli output" runs `cargo run` with a 300 s limit, but a cold build took 335 s on apollo; it passes once the build is warm. Build first or raise the limit.

[2026-12-26T13:41:32Z · bob-cli-17p.1.1] PROPOSED FOLLOW-UP: already tracked by bob-cli-w5 — "synthetic editor updates fit CPU budgets" missed its cursor budget on apollo at load 8-18: clean base 8eced1f2 failed 2 of 3 runs (6.39, 9.65, 7.29 ms), this change 3 of 3 (6.88, 7.32, 8.45 ms), budget 6.5 ms.

[2026-12-26T13:41:41Z · bob-cli-17p.1.1] Refresh hold (api.landingHold v1), walk holds in all five walks and every answer, and the landing token lock are in bob-ledger-tools 1.218.0 and bob-navigation-hotkeys 2.137.0. Verified on apollo: build check, inventory, manifests, and docs check pass; 14,765 of 14,766 unit tests ran without failure in the full run and the one cold-cargo timeout passed on rerun; perf 65 of 66, the miss being bob-cli-w5, which also fails on the clean base. Deployed with bob plugins sync, bundles byte-identical. No real Obsidian run in this phase; landing-proof does that.

## Dependencies

- **Blocks:** [bob-cli-17p.1.5](bob-cli-17p.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-17p.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.1/README.md) | [bob-cli-17p.1.1](bob-cli-17p.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`efaa80d`](https://github.com/bobs-org/bob-cli/commit/efaa80dbd24ab4b180610e1cacc84e72112652ba) | docs(freshness): say walk keys wait until a landing finishes | [bob-cli-17p.1.1](bob-cli-17p.1.1.md) | 2026-12-26 08:43:02 EST |
| bob-plugins | [`bob-plugins@57a858a`](https://github.com/bobs-org/bob-plugins/commit/57a858ab64f6eee2f87b4a40a05435b3ef4cd2a5) | feat(navigation): hold background refreshes until a walk lands | [bob-cli-17p.1.1](bob-cli-17p.1.1.md) | 2026-12-26 08:43:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17p.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-17p.1.2][2] | Landing-hold handoff before rebasing quiet-reports onto it | 1 |
| read-by | [agent:bob-cli-17p.1.4][3] | Read its handoff for cheap-repaints | 1 |
| read-by | [agent:bob-cli-17p.1.5][4] | Need sibling phase results before proving the landing speed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.5/README.md

<!-- sase:referenced-by:end -->
