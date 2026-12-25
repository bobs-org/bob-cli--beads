# Bead: bob-cli-16k.1.5 — Ledger Tools builds and shows the REVIEW group

[Bead Pages](../README.md) / [bob-cli-16k.1](bob-cli-16k.1.md) / bob-cli-16k.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.5` · **Size:** medium
**Created:** 2026-12-25 08:28:30 EST · **Closed:** 2026-12-25 14:04:24 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

## Description

walk_ledger: move due waiting rows into REVIEW in the live queue, keep it current when an agent returns, and paint the footer group with its eye.

## Notes

[2026-12-25T18:58:18Z · bob-cli-16k.1.5] PROPOSED FOLLOW-UP: the s-walk footer miscounts "confirmed N days ago" across a month end — freshnessReviewLaneConfirmedDetail (bob-ledger-tools src/120-freshness-footer.js) subtracts freshnessDayNumberForDateText values, which are YYYYMMDD numbers and not day counts, so a task confirmed 2026-10-28 reads 196 days on 2026-12-24. Older than this phase; not changed here.

[2026-12-25T18:58:30Z · bob-cli-16k.1.5] PROPOSED FOLLOW-UP: scripts/preview-walker-footer.cjs reports failures for its n-create fixture ("next arm contrast is 2.12:1 / 2.64:1", "is not a dashed creation target") — identical on a clean bob-plugins base (84fcf1c7), so the script exits red even when every other fixture passes.

[2026-12-25T18:58:38Z · bob-cli-16k.1.5] PROPOSED FOLLOW-UP: more evidence for bob-cli-w5 — "synthetic editor updates fit CPU budgets" in scripts/test-editor-update-cpu-performance.cjs went over budget under load on apollo with and without this phase. Four interleaved pairs, best cursor ms against a 6.5 budget: this phase 6.93, 6.09, 7.59, 6.39; clean base 7.00, 6.09, 5.78, 5.97.

[2026-12-25T18:58:46Z · bob-cli-16k.1.5] Handoff: Ledger Tools 1.213.0 (freshness namespace v16) is deployed to the vault on apollo with bob plugins sync, without -F. Real-Obsidian checks were NOT run: apollo has no Obsidian or xvfb-run, so only the offline smoke self-test ran. Phase bob-cli-16k.1.9 (live-vault check) should run npm run smoke:obsidian and look at a REVIEW row on a host with Obsidian. For bob-cli-16k.1.8: the agent join lives in src/180c (reviewLaneRow, reviewLaneWaitingOf) and the grouping in src/112-freshness-in-review.js.

[2026-12-25T19:04:12Z · bob-cli-16k.1.5] CPU budget follow-up, settled with 14 balanced pairs under load: cursor mean 8.74 ms with this phase vs 8.61 ms clean base; typing mean 14.71 ms vs 15.10 ms. No measurable effect from this phase; bob-cli-w5 tracks the load-dependent budget.

[2026-12-25T19:04:24Z · bob-cli-16k.1.5] Ledger Tools 1.213.0 groups waiting tasks in REVIEW after GMAIL, in the full build and the single-row fallback; failed lookups stay in PENDING. Freshness namespace v16 has inReviewTier, byTier.in_review and inReviewDue; the footer shows the eye, agent, group and age; the memo follows agentGen. VERIFIED: vectors.json is byte-identical to bob-cli and passes; tests cover a return mid-walk, failed to needs-you on the same note, unread notes at startup, and an invalid config. validate, build:check and docs:check pass. test:unit: 14579 pass, 1 fail (a cargo fixture test that hit its 300 s limit on a cold build; it passes when rerun warm). sase tool run check passed in bob-cli (docs/freshness.md only). Looked at light, dark and narrow footer renders. Deployed with bob plugins sync, no -F. NOT GREEN: test:perf 65 pass, 1 fail (CPU budget, same on clean base, bob-cli-w5); preview-walker-footer n-create fixture (same on clean base). NOT RUN: real-Obsidian smoke, since apollo has no Obsidian; left for bob-cli-16k.1.9.

## Dependencies

- **Depends on:** [bob-cli-16k.1.2](bob-cli-16k.1.2.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16k.1.3](bob-cli-16k.1.3.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.8](bob-cli-16k.1.8.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.9](bob-cli-16k.1.9.md) ◐ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.5/README.md) | [bob-cli-16k.1.5](bob-cli-16k.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`950f8f2`](https://github.com/bobs-org/bob-cli/commit/950f8f2e19f8f2c1b49585ef1f8acb71a42fdea9) | docs(freshness): describe the REVIEW group in Obsidian | [bob-cli-16k.1.5](bob-cli-16k.1.5.md) | 2026-12-25 14:06:00 EST |
| bob-plugins | [`bob-plugins@f46b092`](https://github.com/bobs-org/bob-plugins/commit/f46b0923ea75498189219093f822cc3a15b8f7cd) | feat(ledger-tools): walk returned tasks in a REVIEW group | [bob-cli-16k.1.5](bob-cli-16k.1.5.md) | 2026-12-25 14:07:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.3][1] | See whether the concurrent Ledger Tools phase overlaps bob-plugins edits | 1 |
| read-by | [agent:bob-cli-16k.1.5][2] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16k.1.8][3] | Check what neighbouring phases landed for the plugin phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.8/README.md

<!-- sase:referenced-by:end -->
