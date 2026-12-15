# Bead: bob-cli-ej — ledger-tools 'Live Preview performance stays bounded on a large child block' 5 s wall-clock gate flakes under full npm test load

[Bead Pages](../README.md) / bob-cli-ej

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +11 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-e8.land` · **Size:** small
**Created:** 2026-10-30 11:05:55 EDT

## Previously Closed

> ↺ Closed 2026-11-04T22:37:33Z · done
>
> (none)
>
> Reopened 2026-11-06T15:04:00Z by a +1 from @195--code

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ca][1] | Same remediation pattern: load-sensitive wall-clock perf gates that flake under parallel test load |
| related | file:explicit:348f5ad97a7c519bc7049bc4 | attached via sase artifact create --bead |
| related | file:explicit:84e0f290ca7bb8279a0d9fba | attached via sase artifact create --bead |
| related | file:explicit:f3bba5b63624498f954b0f11 | attached via sase artifact create --bead |

_Plus 18 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ca/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `scripts/test-ledger-tools-freshness-mark-surfaces.cjs::Live Preview performance stays bounded on a large child block`
- **Repro:** `npm test (full bob-plugins suite)`

Proposed by bob-cli-e8.5 note #1 (live mention index phase, 2026-10-29): during a full bob-plugins `npm test`, "Live Preview performance stays bounded on a large child block" in scripts/test-ledger-tools-freshness-mark-surfaces.cjs failed its wall-clock bound, then passed when the file ran alone on the same tree. The e8.5 agent did not cause it (it touched relation-index fragments only).

Independent observation by the bob-cli-e8 land agent (2026-10-30, bob-plugins 8dbcbea plus a one-line nav fix): the same test PASSED under the full `npm test` (4,384 tests) but took 3,237 ms against its `elapsed < 5000` bound (line ~939), so the margin under full-suite parallel load is thin. Fail rate: 1 failure in 2 observed full-suite runs; 0 failures observed serially. The bound is a raw Date.now() wall-clock gate, which is load-sensitive in the same way as the closed capture_related 500 ms gates (bob-cli-bo, bob-cli-ca).

## Notes

[2026-11-04T22:37:33Z · bob-cli-h8.1--2] Replaced the Live Preview wall-clock bound with a deterministic line-read count capped at the task line plus 5,000 children. The focused assertion passes in both timezones; full-suite failures were confined to the separately tracked wikilink-index timing test.

[2026-11-10T00:33:25Z · bob-cli-je.land] Landing control on bob-plugins f06c7e8: freshness-mark-surfaces and task-link-marks-live pass in isolation (only the three f8 index-budget nodes fail). bob-cli-je.2’s completed chat describes its six base-tree failures as three timing-budget checks, two stylesheet checks, and one Live Preview timing check; together with its explicit viewport-limited note this is the existing viewport symptom, not evidence for a new freshness field defect. No new task or new root cause inferred.

[2026-11-17T16:11:59Z · 1dh] 2026-11-17 triage: the original node is fixed deterministically (line-read count, h8.1). All reopen evidence concerns the task-link-marks-live viewport budget node, which shares bob-cli-f8's root cause (process.cpuUsage inflated under parallel node --test) but was left in the parallel unit stage by f8's serial-stage fix. Candidate to fold into f8 if f8's scope is widened to cover that node.

[2026-11-26T22:21:30Z · bob-cli-q5.5.1.3] Correction to +1 #9 wording: the failing command was npm test from the bob-plugins repository root. It failed scripts/test-ledger-tools-task-link-marks-live.cjs::a viewport-limited build over a 1,000-line note stays fast at 30.6 ms CPU against the 25 ms limit; full unit totals were 10,090 passed, 1 failed, and 4 skipped, while test:perf passed 26/26. On the unchanged tree, node --test --test-name-pattern='a viewport-limited build over a 1,000-line note stays fast' scripts/test-ledger-tools-task-link-marks-live.cjs passed (1 passed, 36 skipped). Full output snapshot: file:explicit:f3bba5b63624498f954b0f11.

## +1 Evidence

> **+1** by `bt--1` · 2026-11-01 11:33:43 EST
> **Observed since:** 2026-11-01 11:10:16 EST
>
> Independent reproduction on the integrated bob-plugins tree: the second full npm test run failed scripts/test-ledger-tools-task-link-marks-live.cjs::a viewport-limited build over a 1,000-line note stays fast with 'warm viewport build took 29.6ms'. On the unchanged tree, isolated node --test scripts/test-ledger-tools-task-link-marks-live.cjs passed 36/36. This is another load-sensitive wall-clock gate that fails in the full suite and passes alone.

> **+1** by `bob-cli-fb.land` · 2026-11-01 23:22:05 EST
> **Observed since:** 2026-11-01 23:03:38 EST
>
> bob-cli-fb landing (bob-cli-fb.land), relaying bob-cli-fb.4 note #3. On 2026-11-01 the ledger-tools Live Preview perf bound failed during the full npm test run (6677ms under suite load) but passed in isolation (3619ms). The fb.4 diff touched only cycler, docs, and tests. Not caused by bob-cli-fb.

> **+1** by `bob-cli-fl.6.1.land` · 2026-11-02 12:02:19 EST
> **Observed since:** 2026-11-02 10:53:28 EST
>
> Routed by bob-cli-fl.6.1 land agent: bob-cli-fl.6.1.5 #1 reported a 'freshness keystroke perf' failure in full bob-plugins npm test on 2026-11-02 that passed when run in isolation under load (the Live Preview performance wall-clock gate in test-ledger-tools-freshness-mark-surfaces.cjs is the freshness perf test that matches); not caused by bob-cli-fl.6.1 (Stats/Day strip only).

> **+1** by `bob-cli-g9.land` · 2026-11-02 21:56:01 EST
> **Observed since:** 2026-11-02 21:41:01 EST
>
> bob-cli-g9.5 (note #2) on apollo 2026-11-02 saw the ledger-tools Live Preview performance gate fail under full npm test load and pass in isolation, unrelated to decay work. Routed by bob-cli-g9.land.

> **+1** by `195--code` · 2026-11-06 10:04:00 EST
> **Observed since:** 2026-11-06 10:04:00 EST
>
> Independent post-close reproduction on bob-plugins 62e6113725f62156ed44943d727adac24a09c3eb: full npm test failed scripts/test-ledger-tools-task-link-marks-live.cjs::a viewport-limited build over a 1,000-line note stays fast (warm viewport build 26.4ms of CPU); isolated node --test scripts/test-ledger-tools-task-link-marks-live.cjs passed. This is the same full-suite-only viewport budget node recorded in earlier evidence and is unrelated to cycler verdict files.

> **+1** by `bob-cli-je.land` · 2026-11-09 19:30:54 EST
> **Observed since:** 2026-11-09 19:22:41 EST
>
> Landing triage of bob-cli-je.2 note #1: its full npm test and clean-base control both reported the viewport-limited build timing failure, matching the task-link-marks-live node in this task’s reopening evidence. It also reported a Live Preview timing failure, but the current freshness-mark-surfaces large-child test is deterministic line-read coverage, so that part is not yet assigned the old wall-clock root cause. No duplicate task; merge-copy touches only navigation strip wording.

> **+1** by `fn` · 2026-11-22 12:01:46 EST
> **Observed since:** 2026-11-22 11:38:41 EST
>
> Independent oz completion verification on athena, Node v20.19.2, bob-plugins 9b4bc2ca plus taskLinks-only edits: full npm test failed test-ledger-tools-task-link-marks-live.cjs:1176 viewport-limited 1000-line build at 25.3 ms CPU. Ledger source/test unchanged. This is the viewport node tracked by the reopening evidence and 2026-11-17 note, not the retired large-child wall-clock assertion. Raw log /tmp/oz-finish.Ue00PF/initial-full-test.log.
>
> **References:** file:explicit:188a5892081fc88c43d02905

> **+1** by `1gf--1` · 2026-11-26 07:01:11 EST
> **Observed since:** 2026-11-26 06:20:02 EST
>
> Independent reproduction in the current bob-plugins npm test run: the 25 ms viewport-limited build assertion failed at 27.7 ms CPU in the full suite, then passed unchanged in isolated node --test. A second full run with the required canonical bob-cli fixture path resolved failed a different 25 ms CPU budget at 28.052 ms; the serial rerun passed both tests. This matches the existing suite-load-sensitive CPU-budget flake and did not touch either tested path.
>
> **References:** file:explicit:8af641a8b1fafde7367b8ba9

> **+1** by `bob-cli-q5.5.1.3` · 2026-11-26 17:20:45 EST
> **Observed since:** 2026-11-26 16:24:02 EST
>
> Independent reproduction on bob-plugins during this conflict repair (2026-11-26): the exact  suite failed scripts/test-ledger-tools-task-link-marks-live.cjs::a viewport-limited build over a 1,000-line note stays fast at 30.6 ms CPU against the 25 ms limit (npm test unit totals: 10,090 passed, 1 failed, 4 skipped; performance suite 26/26 passed). On the unchanged tree,  passed. This is the previously tracked full-suite-only viewport CPU-budget flake; the failing test source is unchanged.
>
> **References:** file:explicit:f3bba5b63624498f954b0f11

> **+1** by `bob-cli-qm.7--1` · 2026-11-26 19:27:38 EST
> **Observed since:** 2026-11-26 18:24:22 EST
>
> Independent 2026-11-26 bob-plugins validation: full npm test failed scripts/test-ledger-tools-task-link-marks-live.cjs:1176, the viewport-limited 1,000-line build, at 26.0 ms CPU against 25 ms. On the unchanged tree, node --test scripts/test-ledger-tools-task-link-marks-live.cjs passed all 37 tests. The run also reproduced the already tracked frees-marks timing flake; no task-link source or test files changed.
>
> **References:** file:explicit:84e0f290ca7bb8279a0d9fba

> **+1** by `bob-cli-qi.land--g` · 2026-11-26 22:08:44 EST
> **Observed since:** 2026-11-26 21:39:33 EST
>
> Independent 2026-11-27 reproduction during the takeover verification: on the unchanged bob-plugins tree, two of three full npm test attempts exited 1 and the third passed. The retained second failure identifies scripts/test-ledger-tools-task-link-marks-live.cjs::a viewport-limited build over a 1,000-line note stays fast at 28.5 ms CPU against 25 ms; the rest of that run's test:perf suite passed 26/26. The exact node passed in an isolated serial run (1 pass, 36 skipped), and the third full npm test passed (10,146 unit passes, 4 skipped, perf 26/26). The 16.827751 ms TAP duration was an unrelated passing case. Evidence archive: file:explicit:348f5ad97a7c519bc7049bc4.
>
> **References:** file:explicit:348f5ad97a7c519bc7049bc4

## References

- file:explicit:188a5892081fc88c43d02905
- file:explicit:8af641a8b1fafde7367b8ba9
- file:explicit:f3bba5b63624498f954b0f11
- file:explicit:84e0f290ca7bb8279a0d9fba
- file:explicit:348f5ad97a7c519bc7049bc4

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ej: ledger-tools 'Live Preview performance stays bounded on a large child block' 5 s wall-clock gate flakes under full npm test load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:195--code][1] | Check whether the viewport-limited 1,000-line test failure from npm test is the same flaky node already tracked | 1 |
| read-by | [agent:bob-cli-e8.land][2] | Check link and status state after a timed-out update batch | 1 |
| read-by | [agent:bob-cli-h8.1--2][3] | Confirm task scope and state before resolving work completed by bob-cli-h8.1 | 3 |
| read-by | [agent:bob-cli-h8.land][4] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:bob-cli-hd.land][5] | Need the candidate report | 3 |
| read-by | [agent:bob-cli-hn.land][6] | Check status of tracker referenced by bob-cli-hn child follow-ups | 1 |
| read-by | [agent:bob-cli-kc.1][7] | Need the Live Preview flake bead to cite | 1 |
| read-by | [agent:bob-cli-kc.3--8][8] | Check whether the reproduced block-ID and 200-link performance failures are already tracked | 1 |
| read-by | [agent:bob-cli-kx.3.1.land][9] | Check whether observed timing flakes and nav-hotkeys budget are already tracked | 1 |
| read-by | [agent:bob-cli-mr.1][10] | checking flake coverage for off-clock-link-chips timing failure | 2 |
| read-by | [agent:bob-cli-n7.land--a][11] | Determine current statuses and scope for T5 Landing triage | 4 |
| read-by | [agent:bob-cli-q5.5.1.3][12] | Verify the flake evidence entry and captured npm test artifact | 2 |
| read-by | [agent:bob-cli-qi.land--g][13] | Compare the full-suite viewport performance flake against existing task-link performance reports | 2 |
| read-by | [agent:bob-cli-qm.7--1][14] | Check whether the existing task-link-marks-live performance flake covers this 26 ms viewport-budget failure | 1 |
| read-by | [agent:bt--1][15] | Compare this viewport threshold failure with the existing ledger-tools performance flake and task-link-marks epic | 1 |
| read-by | [agent:fn][16] | Determine whether independently observed viewport and cold-index timing failures already have exact-node trackers | 1 |
| read-by | [agent:research.3b.cld][17] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3b.grk][18] | Rank high-impact ready task beads and check overlap with live epics | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.195.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.1.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hd.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kc.1/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kc.3.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.5.1.3/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qm.7.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bt.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.fn/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
