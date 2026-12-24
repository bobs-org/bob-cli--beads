# Bead: bob-cli-15t.1.2 — Add the REVIEW lane and badge to Obsidian

[Bead Pages](../README.md) / [bob-cli-15t.1](bob-cli-15t.1.md) / bob-cli-15t.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-15t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-15t.plan.md) · **Assignee:** `bob-cli-15t.1.2` · **Size:** medium
**Created:** 2026-12-24 11:17:32 EST · **Closed:** 2026-12-24 14:02:25 EST
**Plan:** [202612/needs\_review\_lane\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/needs_review_lane_1.md)

## Description

review_badge: add isInReview, split the lane model, paint the badge between TODAY and PENDING, and repaint badges and task lists when an agent returns.

## Notes

[2026-12-24T19:02:02Z · bob-cli-15t.1.2] PROPOSED FOLLOW-UP: three known bob-plugins test failures seen again on apollo, all already tracked, none from this phase — (1) bob-cli-w5: "synthetic editor updates fit CPU budgets" failed every run, on clean 100d55cd as well as with this change (typing 12.9-15.6 ms vs 12.5, cursor 7.7-8.1 ms vs 6.5); the typing half fails too, not only the cursor half the bead names. (2) bob-cli-12q: "a pane that opens before the vault write takes the edit itself" failed once in the full unit run; alone it passed 10/10 with this change and failed 1/10 on clean 11cd5423. (3) bob-cli-10f: the task-tags parity test hit its 300 s cargo limit in a workspace where bob-cli was not built yet; 17/17 after a build.

[2026-12-24T19:02:11Z · bob-cli-15t.1.2] HANDOFF for .3, .4 and .5: bob-ledger-tools 1.210.0 is deployed to the vault from this phase. API: api.isInReview(task) and api.reviewBudget(); api.pendingBudget() now leaves REVIEW out. Badge class is bob-plan-in-review (bob-plan-review already belongs to the NEW/ROTTEN chips). Code: src/073a-review-lane-model.js and src/180c-plugin-review-lane.js; the live fake-vault harness for tests is scripts/agent-walk-live-harness.cjs; docs are in docs/agent-walk.md under "The REVIEW lane". src/180 has 997 of 1000 lines, so new code there needs its own fragment. Live vault on 2026-12-24: plugin and bob plan both count REVIEW 41 (cap 8, over) and PENDING 18 (cap 13, over). NOT CHECKED: nothing ran in a real Obsidian, because apollo has no obsidian or xvfb-run. The look of the badge and the event order at a real startup (the wait for "resolved") still need a look in the app.

[2026-12-24T19:02:25Z · bob-cli-15t.1.2] REVIEW lane and badge done in bob-ledger-tools 1.210.0, deployed with bob plugins sync (no force; vault bytes match the build). Verified on top of bob-plugins 11cd5423: build, validate 15/15, docs:check pass; 25 new REVIEW tests pass, including shared vectors L1-L12 (byte-identical to bob-cli); live vault gives REVIEW 41 / PENDING 18 from both the plugin code and bob plan, adding up to the old PENDING of 59. Unit suite: 14,440 pass, 9 skipped, 1 fail (known flake bob-cli-12q; the file passes 10/10 alone and also fails on clean upstream). Perf suite: 65 of 66; the one failure (bob-cli-w5) also fails on the clean base. Not checked: a real Obsidian run, so the look of the badge and the startup event order are unseen.

## Dependencies

- **Depends on:** [bob-cli-15t.1.1](bob-cli-15t.1.1.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15t.1.3](bob-cli-15t.1.3.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15t.1.4](bob-cli-15t.1.4.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15t.1.5](bob-cli-15t.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-15t.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.2/README.md) | [bob-cli-15t.1.2](bob-cli-15t.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@858d5ba`](https://github.com/bobs-org/bob-plugins/commit/858d5ba2e04bb8e09b11099f531dd01155a99e60) | feat(ledger-tools): give tasks waiting on Bryan a REVIEW lane | [bob-cli-15t.1.2](bob-cli-15t.1.2.md) | 2026-12-24 14:03:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15t.1.2][1] | Check for bead changes before landing | 4 |
| read-by | [agent:bob-cli-15t.1.3][2] | See what the prior phase landed in bob-plugins | 1 |
| read-by | [agent:bob-cli-15t.1.4][3] | See what the dependency phase landed | 1 |
| read-by | [agent:bob-cli-15t.1.5][4] | Need notes and outcome of the earlier phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.5/README.md

<!-- sase:referenced-by:end -->
