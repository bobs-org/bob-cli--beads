# Bead: bob-cli-13b.2 — Make macos-ci-check survive quota limits and long queues

[Bead Pages](../README.md) / [bob-cli-13b](README.md) / bob-cli-13b.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.2` · **Size:** medium
**Created:** 2026-12-22 13:25:31 EST · **Closed:** 2026-12-22 23:05:25 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

## Description

gate-wait: wait out GitHub rate limits, poll with free conditional requests, time queueing and running separately, and keep the branch when a cancel fails.

## Notes

[2026-12-22T18:52:45Z · bob-cli-13b.2] Progress: the script, offline suite, and docs/develop/ci.md are changed in both repos (uncommitted in this workspace; script and suite pass cmp). Verified: 100 of 100 offline tests in each repo, just docs-check with both docs trees, a live read-only --landed poll, and a one-minute live precommit run (51141222123) that pushed, polled, cancelled its run, and deleted its branch. Remaining: the full live precommit check, landing both repos, then --landed.

[2026-12-23T00:01:48Z · bob-cli-13b.2--1] Live precommit result: exit 2, no pass, caused by the Mac shortage. Run 51141692807 on snapshot ea7ccb1a, 4h52m. The script behaved as designed: it waited out a real spent quota (668s, until the reset time) and went on, kept the queue and run limits apart, reran two confirmed misses, stopped at the 14400s queue limit, cancelled the run, and deleted the branch (both confirmed on GitHub). All three required jobs passed on those exact files, but never in one attempt: test (1/2) in attempt 1, package and test (2/2) in attempt 2.

For bob-cli-13b.3 (gate-reuse, item 1): this run shows the cost of rerunning the whole workflow. test (1/2) had already passed when retry 1 reran everything because two other jobs missed a Mac. The repeated test (1/2) then missed a Mac in attempt 2 and was still queued in attempt 3 when the limit passed. With --failed, the check would have been green when test (2/2) finished at 22:38 UTC, about 3h45m in.

After fetching both repos: 100 of 100 offline tests pass in each, the other five Mac script suites pass, and docs-check passes with both docs trees. Remaining: land both repos, then one live --landed check.

[2026-12-23T04:05:25Z · bob-cli-13b.2--2] Landed as bob-cli d2e9ebaa and bob-mac-capture ce274e64, both on origin/master. The script and its suite are byte-identical across the two repos on current master (cmp at 94c80dd4 and 562830e3).

Verified offline, rerun today on current master after 13b.1's job merge: 100 of 100 tests in each repo. docs-check passes with both docs trees; it used the installed bob built from d2e9ebaa (BOB_BIN), because the first try hit its 10-minute build limit waiting for a compile slot. bob-cli's CI workflow is green on d2e9ebaa.

Neither live check passed. Both exited 2 because GitHub was short of Macs, and the script followed its documented limits each time:
- Precommit, run 51141692807, 4h52m: waited out a real spent quota (668s), reran two confirmed misses, stopped at the 14400s queue limit, cancelled its run and deleted its branch. All three required jobs passed on those files, but never in one attempt. See note 2.
- --landed, run 51204048254 on ce274e64, 3h36m: test (1/2) passed; package and test (2/2) were cancelled before any step ran; check was skipped. No retry, because master had moved past the commit, which docs/develop/ci.md documents and the suite tests. The queue limit excluded the 883s that test (1/2) ran, so the separate queue and run limits work live. So ce274e64 has no complete Mac pass; it changes no Swift.

For the epic: this is live evidence for the gap already noted as open on bob-cli-13b, that --landed never reruns a missed job once master moves. Three commits landed during this check, so on a busy day that retry rarely applies.

## Dependencies

- **Blocks:** [bob-cli-13b.3](bob-cli-13b.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13b.4](bob-cli-13b.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.2.md) | [bob-cli-13b.2](bob-cli-13b.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d2e9eba`](https://github.com/bobs-org/bob-cli/commit/d2e9ebaa0e7c7b0a8eae5ca9896bd689da93eecb) | fix(ci): keep macos-ci-check alive through rate limits and long queues | [bob-cli-13b.2](bob-cli-13b.2.md) | 2026-12-22 19:02:53 EST |
| bob-mac-capture | [`bob-mac-capture@ce274e6`](https://github.com/bobs-org/bob-mac-capture/commit/ce274e645093062c2f393371667dc927ccd53bf3) | fix(ci): keep macos-ci-check alive through rate limits and long queues | [bob-cli-13b.2](bob-cli-13b.2.md) | 2026-12-22 19:03:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.land][1] | Map leftover issues onto this phase | 1 |
| read-by | [agent:bob-cli-13b.1--1][2] | Check whether gate-wait landed and what it changed in the shared docs page | 1 |
| read-by | [agent:bob-cli-13b.2--1][3] | Need the phase scope, notes and design file to finish the phase | 1 |
| read-by | [agent:bob-cli-13b.land][4] | Cross-check landing dispositions against any updated phase proposals | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.1.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.2.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.land.md

<!-- sase:referenced-by:end -->
