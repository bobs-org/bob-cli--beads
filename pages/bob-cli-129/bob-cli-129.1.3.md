# Bead: bob-cli-129.1.3 — Show the excess beside t in the Mac idle agenda

[Bead Pages](../README.md) / [bob-cli-129.1](bob-cli-129.1.md) / bob-cli-129.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.md) · **Assignee:** `bob-cli-129.1.3` · **Size:** medium
**Created:** 2026-12-21 21:58:32 EST · **Closed:** 2026-12-22 07:30:51 EST
**Plan:** [202612/today\_walk\_attention.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md)

## Description

capture: Render Bob's saved Today mark in selector order in bob-mac-capture. Prove badge and mark change together, preserve other refreshes, update docs and pass macOS checks.

## Notes

[2026-12-22T04:52:57Z · bob-cli-129.1.3] PROPOSED FOLLOW-UP: bob-mac-capture CI test step is close to its 1200 s watchdog — green runs 50960960780 and 50968898270 spent 1084 s and 1164 s in xctest, so ordinary runner variance can turn master red; raise the watchdog or split the suite.

[2026-12-22T04:53:12Z · bob-cli-129.1.3] PROPOSED FOLLOW-UP: likely flaky bob-mac-capture test SaseLspStoreTests.testFenceReindentsAMultilineInsertWithTheStructuralPrefix — it threw timedOut("sase menu") on master cc531abc (run 50970567794, 1 of 6886) before any bob-cli-129.1.3 change landed; not yet reproduced as a pass on the same tree.

[2026-12-22T06:51:56Z · bob-cli-129.1.3--3] PROPOSED FOLLOW-UP: Scripts/macos-ci-check (byte-identical copies in bob-cli and bob-mac-capture) reports an exhausted GitHub REST quota as "gh is not authenticated" and exits 2 at once. AUTH_MARKERS matches any "http 403", so "API rate limit exceeded" is never retried, and the same error blocks cancelling the run. Seen 2026-12-22 06:48 UTC on run 50989214950, whose macOS job was still running. Suggested fix: classify "rate limit exceeded" before auth and wait for the reset within the deadline; a poll slower than 10 s would also use less of the shared 5000/hour.

[2026-12-22T12:30:51Z · bob-cli-129.1.3--7] Landed in bob-mac-capture as 64eb0e172eb612e2c911260389f69e19adda5ac0 (16 paths, tree 7b44d3e5).

Master macOS CI: run 51025867326 is green on attempt 3 with every required step (7018 tests, 0 failures, 2 skipped, including the 6 TodayWalkMarkTests; the Test step's xctest time was 1105 s). Attempts 1 and 2 never got a hosted macOS runner and ran no steps.

Pre-landing: run 50998467093 was green on tree 5cd7350637d94414ba10d6420987f5cf5ecde07b (base 5fbaf5fe). Run 50989214950 on that same tree failed only on the known flake bob-cli-12h. Master then moved three commits and the change merged without conflicts. Rerun on the merged tree 7b44d3e5: lint exit 0, portable build, 3751 portable tests with 0 failures and 2 skipped (8 class shards), check-scripts, docs-check, and a scratch Mac bundle plus all four test-target typechecks. The merged tree had no pre-landing macOS CI run of its own; its hosted tests first ran in the master run.

Renders: 620 and 760 pt in light, dark and high contrast, with s t w b, Keep intact and Today whole. They were made before the merge, which changed the agenda pane background from upstream.

Timings, base to final, on the earlier base ddd17efb (best p50, red-Today fixture, alternating runs on a loaded Mac): decode 0.093 to 0.097 ms; presentation 0.043 to 0.043; cold measure 17.95 to 18.77 (+4.6%); warm replan 0.130 to 0.131; title measure 1.98 to 2.27 (+14.5%, the fourth mark). All are inside the 20% gate. Total CPU instructions rose about 9%. Heavy fixture cold measure best p50 went from 290 to 267 ms.

NOT measured: the 60 ms hotkey budget in the running app.

## Dependencies

- **Depends on:** [bob-cli-129.1.1](bob-cli-129.1.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-129.1.4](bob-cli-129.1.4.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-12d.1.4](../bob-cli-12d/bob-cli-12d.1.4.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-129.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.1.3.md) | [bob-cli-129.1.3](bob-cli-129.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@64eb0e1`](https://github.com/bobs-org/bob-mac-capture/commit/64eb0e172eb612e2c911260389f69e19adda5ac0) | feat(capture): show the Today link excess beside t in the idle agenda | [bob-cli-129.1.3](bob-cli-129.1.3.md) | 2026-12-22 04:46:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.3--5][1] | Check notes and gates before landing the t mark | 1 |
| read-by | [agent:bob-cli-129.1.4][2] | Need the notes and results of the earlier phases to verify parity | 1 |
| read-by | [agent:research.bob-cli-13a.cdx][3] | Verify original CI changes, earlier test failures, and conflicts without relying on swarm reports | 1 |
| read-by | [agent:research.bob-cli-13a.gem][4] | Investigate macOS CI waiting times for bob-cli-13a | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.1.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
