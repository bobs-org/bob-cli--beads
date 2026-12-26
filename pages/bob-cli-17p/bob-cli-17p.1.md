# Bead: bob-cli-17p.1 — Make the review walk open the next note at once

[Bead Pages](../README.md) / [bob-cli-17p](README.md) / bob-cli-17p.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-17p.plan.md) · **Assignee:** `bob-cli-17p.1.land`
**Created:** 2026-12-26 08:04:59 EST · **Closed:** 2026-12-26 15:40:56 EST
**Plan:** [202612/review\_walk\_landing\_speed\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/review_walk_landing_speed_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md

<!-- sase:links:end -->

## Description

Answering a row in the morning review walk opens the next note right away, because Obsidian no longer repaints every open tab for reports that did not change.

## Notes

[2026-12-26T20:19:16Z · bob-cli-w6.land--code] DISCOVERED ISSUE: d345828de (bob-cli-17p.1.5) added the decision record walk-landings-take-half-a-second without regenerating the published docs, so docs-check on clean master fails with 'out of date: docs/develop/decisions.md (run just docs-gen)'. Fix: run just docs-gen and commit the result. bob-cli-17y.1.1 and .1.2 also noted it. It also turns docs-check red in bob-mac-capture, which checks against bob-cli master. Found while landing bob-cli-w6.

[2026-12-26T20:40:56Z · bob-cli-17p.1.land] LANDING (bob-cli-17p.1.land). Read every epic commit: bob-plugins 57a858ab, 6eae5713, 7b5b7d40, 9166f618, 491bbb1b; bob-cli efaa80dbd, d345828de. They do what the phase notes say and follow the five reviewer decisions. The write guards still read `stale`, and every display reader moved to `outdated` and `checking`. The only phase without a commit is mac-rollout, as planned. No epic symbols, and bob-cli has no symvision recipe.

SPEED (athena, five tabs, 20 landings per build, notice to next note): median 3.01 s to 0.51 s, worst 3.84 s to 0.73 s. The worst case meets the target. The median misses 0.5 s by about 0.01 s: bob-cli-184.

CHECKS on apollo: bob-plugins 491bbb1b: build check, inventory and manifests pass; 14,940 of 14,950 unit tests pass, 9 skipped, 1 cold-build timeout (bob-cli-10f) that passes with bob built; perf 73 of 74, the miss is bob-cli-w5. On newer master b7a3d8d1, 314 tests of the changed parts pass. bob-cli: docs-check passes all 10 gates. just check failed on one timing test out of 11,403 library tests (bob-cli-gz), which passes alone 3 of 3. It ran before the one-line memory fix below.

FIXED IN THIS LANDING, all caused by the epic: (1) note 1 above, docs/develop/decisions.md was not regenerated after d345828de. (2) The new decision record named a page path that is not published, which docs-check reported next; it now says docs/develop/plugins/profiler.md. (3) The flaky settleWrite wait in the bank-cards test: bob-cli-17z, closed.

INTEGRATION: read the commits that landed meanwhile (WIP badge, green robots, I and A keys, day card snooze pill, taskAgents API, agent recipes). None starts report reads or repaints that need the new lanes. The apollo vault is up to date. The Mac has the builds of current master, which include the epic, and Obsidian was restarted there at 13:59 EST, so the landing timer is live.

CLOSED: bob-cli-ri (7b5b7d40, 9166f618). bob-cli-p2 stays open, because the failure_backoff decision was no.

FILED: bob-cli-184 (17p.1.5 note 2), bob-cli-185 (17p.1.5 note 3), bob-cli-186 (17p.1.2 note 2), and bob-cli-187, the Mac timing check, snoozed to 2026-12-28 noon EST. The plan's two extra items were already filed as bob-cli-17q and bob-cli-17r.
ADDED EVIDENCE INSTEAD OF FILING: bob-cli-w5 (.1 note 3, .2 note 4, .3 note 4, .5 note 4), bob-cli-10f (.1 note 2, .5 note 4), bob-cli-12q (.2 note 3), bob-cli-17a (.2 note 5), bob-cli-141 (.3 note 2), bob-cli-12u (.3 note 3), bob-cli-36 (.5 note 5).
DECLINED: the other timing misses in .2 note 4 (session open, typed keystroke, tree index). They passed here, and the same load misses are tracked by bob-cli-pg and bob-cli-vi.

NOT CHECKED: landing speed on the Mac. One real answer there so far took about 1.03 s from notice to paint, a little over the worst-case target; bob-cli-187 follows up.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-17p.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.land/README.md) | [bob-cli-17p.1](bob-cli-17p.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b63199a`](https://github.com/bobs-org/bob-cli/commit/b63199ac034306bf0584db46aaab18ba806d0e10) | docs(memory): publish the review walk's landing target | [bob-cli-17p.1](bob-cli-17p.1.md) | 2026-12-26 15:42:25 EST |
| bob-plugins | [`bob-plugins@cd6184a`](https://github.com/bobs-org/bob-plugins/commit/cd6184a04d108a0e6ad17ecede428589fb097c62) | test(ledger-tools): wait for the bank recheck timer instead of 20 turns | [bob-cli-17p.1](bob-cli-17p.1.md) | 2026-12-26 15:43:07 EST |
| bob-cli--plans | [`bob-cli--plans@e74e93e`](https://github.com/bobs-org/bob-cli--plans/commit/e74e93ecb3686a343316d20aeb2b76f9a9f6eb7c) | docs(plans): mark the review walk landing speed plan done | [bob-cli-17p.1](bob-cli-17p.1.md) | 2026-12-26 15:43:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17p.1.3][1] | Epic notes and handoffs | 1 |
| read-by | [agent:bob-cli-17p.1.4][2] | Need sibling phase status and notes | 1 |
| read-by | [agent:bob-cli-17p.1.5][3] | Need sibling phase results before proving the landing speed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.5/README.md

<!-- sase:referenced-by:end -->
