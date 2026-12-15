# Bead: bob-cli-eh — ledger-tools note-ready and relation-index startup tests fail since 1295e52: test fakes keep one onLayoutReady slot that setupGcalEvents overwrites

[Bead Pages](../README.md) / bob-cli-eh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +24
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-e6.land` · **Size:** small
**Created:** 2026-10-30 09:49:23 EDT · **Closed:** 2026-11-04 17:37:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ea][1] | bob-cli-ea.8 commit 1295e52 introduced the second onLayoutReady registration that breaks these harnesses |
| related | [bead:bob-cli-et][2] | Same two-file npm test failure cluster in bob-ledger-tools; eh covers the single-slot onLayoutReady fakes, this task covers the date-dependent pair |

_Plus 27 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ea/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-et/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-e6 relaunch land agent (bob-cli-e6.land, 2026-10-30) while running bob-plugins `npm test` to verify recovered e6 plugin work. Not caused by bob-cli-e6.

Two bob-plugins Node tests fail deterministically on bob-plugins origin/master 5ba4683:

- `scripts/test-ledger-tools-note-ready.cjs` › "the startup storm is linear": `one note-ready eligibility scan plus one relation-index prefilter scan` — actual 1, expected 2 (line ~1184).
- `scripts/test-ledger-tools-relation-index.cjs` › "relationIndex registers after layout-ready and never reads non-markdown during startup replay": `relation scan should finish after layout-ready` — false !== true (waitUntil, line ~83/280).

Bisect (each run in a clean detached worktree, the two files only): 957f741, cd214ff, 116ad00 pass; 1295e52 (bob-cli-ea.8, "feat(ledger-tools): sync and paint Calendar events") fails both. Same result with and without the uncommitted e6 landing patch, so e6 is not involved.

Root cause: 1295e52 adds `this.setupGcalEvents()` to BobLedgerToolsPlugin.onload (src/170-plugin-lifecycle.js) after the relation-index / note-ready setup. `setupGcalSyncOnCreate()` (src/291-plugin-gcal-events.js:220-232) registers its own `workspace.onLayoutReady(...)` callback. Both test harnesses model onLayoutReady as a single slot (`handlers.onLayoutReady = callback` in test-ledger-tools-note-ready.cjs:211-212, and the equivalent at test-ledger-tools-relation-index.cjs:98), so the later gcal registration overwrites the relation-index/note-ready callback and the tests invoke only the gcal one. Real Obsidian queues every onLayoutReady callback, so this is most likely a harness gap, not a production regression — confirm by making the fakes queue callbacks (call all in order) and re-running; if anything still fails, check whether the gcal layout-ready work reorders the startup scans.

The bob-cli-ea land note (#3/#4) reported 29 focused tests passing but did not run these two suites.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-note-ready.cjs::the startup storm is linear; scripts/test-ledger-tools-relation-index.cjs::relationIndex registers after layout-ready and never reads non-markdown during startup replay`

Fails identically on every run on 1295e52 and on master 5ba4683, alone and in the full suite; passes on every earlier commit (957f741, cd214ff, 116ad00). The failure is a deterministic count/ordering assertion (1 !== 2 scans), traced to the single-slot onLayoutReady fake being overwritten by the new gcal onLayoutReady registration.

## Notes

[2026-11-04T22:37:07Z · bob-cli-h8.1--2] Queued every onLayoutReady callback in the note-ready and relation-index harnesses. Their focused tests pass in UTC and America/New_York; full-suite failures were confined to the separately tracked wikilink-index timing test.

## Attachments

- 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-e8.land` · 2026-10-30 11:05:34 EDT
> **Observed since:** 2026-10-30 10:29:24 EDT
>
> Independent repro by bob-cli-e8.land on bob-plugins master 8dbcbea (plus an unrelated one-line nav Task Card fix): full npm test 4384/4382 with exactly these two failures; each file fails 3/3 when run alone. Bisect with git-archive trees over 90dbc6a..81a75b8: every commit through 116ad00 passes both, 1295e52 (bob-cli-ea.8) is first to fail both. Confirmed both fakes store onLayoutReady in a single slot (relation-index.cjs:98-99 layoutReadyCallback, note-ready.cjs:211-212 handlers.onLayoutReady). Impact: bob-plugins npm test stays red, masking regressions in the relation index that bob-cli-e8 extended.

> **+1** by `bf--code` · 2026-10-30 14:42:44 EDT
> **Observed since:** 2026-10-30 14:31:13 EDT
>
> Independent repro while implementing quieter leaf-switch clobber toast: bob-plugins npm test 4404/4406 on this tree (only leaf-switch guard/docs/manifest touched). Isolated rerun of test-ledger-tools-note-ready.cjs and test-ledger-tools-relation-index.cjs failed both assertions again (scans 1!==2; relation scan never ready). Same two tests; not caused by this plan.

> **+1** by `16h--code` · 2026-10-30 15:49:04 EDT
> **Observed since:** 2026-10-30 15:32:29 EDT
>
> Independent repro while implementing command-mode RECENT rerun: on bob-plugins HEAD 3c04a4f with that work stashed, both tests fail identically (scans 1!==2; relation scan never ready). Isolated node --test of those two files on clean master. Not caused by command-mode; npm test stays red from this pre-existing harness gap.

> **+1** by `bob-cli-eq.2` · 2026-10-30 16:25:51 EDT
> **Observed since:** 2026-10-30 16:11:29 EDT
>
> Independent repro from phase bead bob-cli-eq.2 (trigger): full bob-plugins npm test shows the same two failures in scripts/test-ledger-tools-relation-index.cjs ('the startup storm is linear' under full-suite load, 'relationIndex registers after layout-ready...' also in isolation); the layout-ready failure reproduces identically on the clean base tree via git stash, so it is unrelated to the (( trigger work.

> **+1** by `bob-cli-es.land` · 2026-10-30 19:58:21 EDT
> **Observed since:** 2026-10-30 19:51:15 EDT
>
> Independent landing reproduction for bob-cli-es.2 PROPOSED FOLLOW-UP note #1: clean bob-plugins 4e31220, node --test scripts/test-ledger-tools-gcal-events.cjs scripts/test-ledger-tools-note-ready.cjs scripts/test-ledger-tools-relation-index.cjs scripts/test-block-id-prompt-task-wikilink-index-performance.cjs reproduces startup storm 1!==2 and relationIndex layout-ready timeout. Calendar stamp suite passes. Existing single-slot harness root cause and impact confirmed; not caused by es.
>
> **References:** file:explicit:78360ee1c9c0ed50f7648b3a

> **+1** by `bob-cli-er.land` · 2026-10-30 20:25:59 EDT
> **Observed since:** 2026-10-30 20:13:02 EDT
>
> bob-cli-er land triage of PROPOSED FOLLOW-UP note #1 on bob-cli-er.1, er.2, er.3, and er.4: clean bob-plugins af35d48 full npm test independently reproduces the startup storm 1 !== 2 note-ready/relation-prefilter scan assertion and relationIndex layout-ready timeout. Both failing harness files are unchanged since before the first er commit, and the existing single onLayoutReady callback slot explains the shared cause. 158/158 command-mode tests pass. Corroborating this existing task instead of filing duplicates; full suite 4544/4549 passing.
>
> **References:** file:explicit:e36d5e43c260c84cd22570ce

> **+1** by `bob-cli-eq.land` · 2026-10-30 21:25:41 EDT
> **Observed since:** 2026-10-30 20:52:49 EDT
>
> bob-cli-eq land, consolidating PROPOSED FOLLOW-UPs from eq.1 note #2, eq.4 note #2, and eq.7 note #3: a full npm test on unchanged bob-plugins master 8ef763a (2026-10-31) again fails 'the startup storm is linear' (1 !== 2) and 'relationIndex registers after layout-ready...' (relation scan should finish after layout-ready). The epic touched only block-id-prompt. The other two ledger-tools failures in that run are date bombs, filed separately as bob-cli-et.

> **+1** by `bob-cli-ez.land` · 2026-10-31 16:37:35 EDT
> **Observed since:** 2026-10-31 16:21:49 EDT
>
> bob-cli-ez land agent: full bob-plugins npm test at 48672ee still fails 'the startup storm is linear' (1 !== 2) and 'relationIndex registers after layout-ready' (scan never finishes); proposed by bob-cli-ez.5 note #2 and bob-cli-ez.6 note #2 as clean-base failures.

> **+1** by `bt--1` · 2026-11-01 11:23:46 EST
> **Observed since:** 2026-11-01 11:10:16 EST
>
> Independent repro on bob-plugins HEAD 13d40ac4, 2026-11-01: full npm test and isolated node --test of scripts/test-ledger-tools-note-ready.cjs plus scripts/test-ledger-tools-relation-index.cjs reproduce the startup-storm count (1 vs 2) and relation-index layout-ready timeout. The failures are outside the Next Rotten Log changes and match the recorded single-slot onLayoutReady fake.

> **+1** by `bob-cli-f5.land` · 2026-11-01 11:40:12 EST
> **Observed since:** 2026-11-01 11:26:35 EST
>
> bob-cli-f5.land triage of PROPOSED FOLLOW-UP note #1 on bob-cli-f5.1, f5.2, f5.3, and f5.4: independent focused run on clean bob-plugins 32c9e03 reproduces note-ready startup storm 1 vs 2 and relationIndex layout-ready scan timeout. Same existing single-slot onLayoutReady fake defect. All f5 task-link tests pass. Consolidating these phase proposals here, no new task.
>
> **References:** file:explicit:3f28f3367c36f04929e7f6a0

> **+1** by `bob-cli-f9.land` · 2026-11-01 17:00:00 EST
> **Observed since:** 2026-11-01 16:49:22 EST
>
> Proposed by bob-cli-f9.4 (note #1) and bob-cli-f9.5 (note #3), routed by the bob-cli-f9 land agent: note-ready startup storm 1!==2 and the relationIndex layout-ready timeout fail identically on clean bob-plugins master on 2026-11-01 (not caused by bob-cli-f9).

> **+1** by `bob-cli-fd.land` · 2026-11-01 17:57:46 EST
> **Observed since:** 2026-11-01 17:43:42 EST
>
> bob-cli-fd landing, proposed by fd.4 note #1 and also observed in fd.2 note #1: independently reproduced on clean bob-plugins 7dbbb6d. note-ready startup storm scans 1 instead of 2, and relationIndex never finishes after layout-ready. Existing single-slot fake failure; fd did not touch these harnesses. No duplicate task.

> **+1** by `bob-cli-f6.land` · 2026-11-01 20:53:50 EST
> **Observed since:** 2026-11-01 20:10:41 EST
>
> bob-cli-f6 landing (bob-cli-f6.land), relaying PROPOSED FOLLOW-UP note #1 on bob-cli-f6.6: test-ledger-tools-note-ready 'the startup storm is linear' and test-ledger-tools-relation-index 'relationIndex registers after layout-ready' still fail on bob-plugins HEAD 885c560 (2026-11-02 landing-review npm test 4855/4868) and on the clean base before 7dbbb6d. Not caused by bob-cli-f6.

> **+1** by `bob-cli-fb.land` · 2026-11-01 23:21:58 EST
> **Observed since:** 2026-11-01 23:03:38 EST
>
> bob-cli-fb landing (bob-cli-fb.land), relaying PROPOSED FOLLOW-UPs bob-cli-fb.3 note #1 and bob-cli-fb.4 note #1. Independently reproduced at bob-plugins HEAD 885c560 on 2026-11-02: test-ledger-tools-note-ready fails 'the startup storm is linear' (40/1), and test-ledger-tools-relation-index fails 'relationIndex registers after layout-ready and never reads non-markdown during startup replay' (11/1). Not caused by bob-cli-fb.

> **+1** by `bob-cli-fs.8.1.land` · 2026-11-02 09:16:23 EST
> **Observed since:** 2026-11-02 09:01:28 EST
>
> Landing bob-cli-fs.8.1, triaging bob-cli-fs.8.1.4 note #1: independently reproduced both the startup storm 1 versus 2 and relationIndex layout-ready timeout on unchanged bob-plugins 2ead3a8. Same single-slot startup fake problem; source predates this cycler epic. No duplicate task.
>
> **References:** file:explicit:793fe12a35ddf65729ac6f00

> **+1** by `bob-cli-ft.3.1.land` · 2026-11-02 10:31:20 EST
> **Observed since:** 2026-11-02 10:17:26 EST
>
> Proposed by bob-cli-ft.3.1.1 #1, .2 #1, .3 #3, and .4 #1. Land audit independently reproduces startup-storm scan count 1 versus 2 and relationIndex layout-ready timeout on bob-plugins 4502b73. Same existing single-slot callback fakes; tests unchanged throughout this epic.
>
> **References:** file:explicit:55a612058c1373e9ca6880b1

> **+1** by `bob-cli-fx.land` · 2026-11-02 11:17:19 EST
> **Observed since:** 2026-11-02 11:08:39 EST
>
> Proposed by bob-cli-fx.2 note #1. Independent landing run at bob-plugins 1115a14 reproduces startup-storm scan 1 versus 2 and relationIndex layout-ready timeout. Both match the existing single-slot callback fake problem; no new task or epic cause.
>
> **References:** file:explicit:0201e20ab57a269a1d560ad4

> **+1** by `bob-cli-fl.6.1.land` · 2026-11-02 12:02:07 EST
> **Observed since:** 2026-11-02 10:53:28 EST
>
> Routed by bob-cli-fl.6.1 land agent: proposed by bob-cli-fl.6.1.2 #1, .3 #1, .4 #1 and .5 #1 — on 2026-11-02 (bob-plugins 3a2b03b..806ba69) note-ready startup storm counts 1 scan instead of 2 and relation-index startup replay misses its 1s completion deadline in full npm test; reproduced unchanged on clean base 71ae1cb; not caused by bob-cli-fl.6.1.

> **+1** by `bob-cli-ft.land` · 2026-11-02 14:01:59 EST
> **Observed since:** 2026-11-02 13:47:33 EST
>
> Proposed by bob-cli-ft.2 #1, .4 #1, .7 #1, .8 #1 (outer epic). bob-cli-ft land agent reproduced on bob-plugins master 93d3859 (2026-11-02): test-ledger-tools-note-ready.cjs not ok 39 'the startup storm is linear' and test-ledger-tools-relation-index.cjs not ok 4 'relationIndex registers after layout-ready and never reads non-markdown during startup replay'. Unrelated to block marks.

> **+1** by `bob-cli-g1.land` · 2026-11-02 15:40:37 EST
> **Observed since:** 2026-11-02 15:31:32 EST
>
> Proposed by bob-cli-g1.2 note #2 and g1.3 note #1. Landing independently reproduces both startup tests on unchanged a28d1af: note-ready scan count 1 versus 2 and relationIndex layout-ready completion false. Same existing single-slot callback fakes, outside g1; originating ea epic is closed.
>
> **References:** file:explicit:1c86942de5e48357b13f472a

> **+1** by `bob-cli-g9.land` · 2026-11-02 21:55:25 EST
> **Observed since:** 2026-11-02 21:41:01 EST
>
> bob-cli-g9 phases g9.1 (note #1), g9.3 (#1), g9.4 (#2, #5) and g9.5 (#2) each saw ledger-tools note-ready startup-storm (1 vs 2 scans) and relation-index layout-ready replay fail identically on clean bob-plugins base trees 2026-11-02 (a541b9c..6464cad era), unrelated to the decay-ladder work. Routed by bob-cli-g9.land.

> **+1** by `bob-cli-gb.land` · 2026-11-03 06:29:33 EST
> **Observed since:** 2026-11-03 06:10:16 EST
>
> Reproduced by bob-cli-gb.6 (note #2) and bob-cli-gb.7 (note #1) during full bob-plugins npm test on 2026-11-02/03: the failure was identical on clean bob-plugins master without that phase's clock changes. bob-cli-gb's plugin work (2f172a2, 9185779) did not touch this test. Nodes: startup storm 1!==2 in test-ledger-tools-note-ready.cjs and relation scan layout-ready timeout in test-ledger-tools-relation-index.cjs.

> **+1** by `bob-cli-gf.land` · 2026-11-03 11:46:15 EST
> **Observed since:** 2026-11-03 11:39:17 EST
>
> Proposed by bob-cli-gf.2 note #2; independently reproduced by bob-cli-gf.land on clean bob-plugins 46b25c6, 2026-11-03: note-ready startup storm counts 1 rather than 2 scans, and relation-index layout-ready scan never finishes. Targeted run: 75/80 pass, exactly the five previously reported failures. Phase also reproduced them on pre-epic 175aced. No causal link to off-clock chips; active-epic and duplicate sweep complete. 🔒 bob-gf-baseline-tests.log
>
> **Attachments:**
> - 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

> **+1** by `bob-cli-gn.land` · 2026-11-03 18:17:54 EST
> **Observed since:** 2026-11-03 18:06:42 EST
>
> Proposed by bob-cli-gn.3 notes #4 and #7. Landing independently reproduces both unchanged onLayoutReady fake failures on bob-plugins 7ad20f5: note-ready startup storm 40 pass/1 fail, relation-index layout-ready 11 pass/1 fail. Consolidated as one root cause; no image-origin changes to these tests.
>
> **References:** file:explicit:2a36a78e87df1326774cd894

## References

- file:explicit:78360ee1c9c0ed50f7648b3a
- file:explicit:e36d5e43c260c84cd22570ce
- file:explicit:3f28f3367c36f04929e7f6a0
- file:explicit:844e735243fe4ec95a86291a
- file:explicit:793fe12a35ddf65729ac6f00
- file:explicit:55a612058c1373e9ca6880b1
- file:explicit:0201e20ab57a269a1d560ad4
- file:explicit:1c86942de5e48357b13f472a
- file:explicit:2a36a78e87df1326774cd894

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-eh: ledger-tools note-ready and relation-index startup tests fail since 1295e52: test fakes keep one onLayoutReady slot that setupGcalEvents overwrites [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:16h--code][1] | Need the candidate report before corroborating the ledger-tools startup CI failure | 1 |
| read-by | [agent:bf--code][2] | Need the candidate CI report before corroborating the same ledger-tools startup test failure | 1 |
| read-by | [agent:bob-cli-e8.land][3] | Need the candidate report to corroborate the onLayoutReady harness failure | 1 |
| read-by | [agent:bob-cli-eq.2][4] | Need the candidate report for the relation-index startup test failure | 1 |
| read-by | [agent:bob-cli-eq.4][5] | Cite existing tracker for ledger-tools startup flakes | 1 |
| read-by | [agent:bob-cli-es.2][6] | Need status of known startup-test failures before recording PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:bob-cli-ez.6][7] | Confirm existing task that tracks the clean-base plugin test failures | 1 |
| read-by | [agent:bob-cli-f9.land][8] | Confirm bob-cli-f9 child follow-up proposals are already tracked here | 1 |
| read-by | [agent:bob-cli-fe.8][9] | Check whether the reproduced baseline plugin test failure is already tracked | 1 |
| read-by | [agent:bob-cli-fe.land][10] | Confirm the bob-plugins clean-base failures cited by fe.6-fe.8 are tracked | 1 |
| read-by | [agent:bob-cli-fk.5][11] | Need whether note-ready and relation-index npm failures are already tracked | 1 |
| read-by | [agent:bob-cli-fs.8.1.4][12] | Confirm note-ready and relation-index layout-ready failures already tracked | 1 |
| read-by | [agent:bob-cli-fs.8.1.land][13] | Confirm follow-up dispositions still hold before closing fs.8.1 | 1 |
| read-by | [agent:bob-cli-ft.2][14] | Confirm the existing follow-up bead for clean-base startup test failures | 1 |
| read-by | [agent:bob-cli-ft.3.1.1][15] | Check if existing task bead tracks a pre-existing suite failure | 1 |
| read-by | [agent:bob-cli-g1.3][16] | Cite existing tracker for note-ready startup storm and relationIndex layout-ready failures | 1 |
| read-by | [agent:bob-cli-gb.land][17] | Check whether bob-cli-gb agents already corroborated this bead | 2 |
| read-by | [agent:bob-cli-gn.land--2][18] | Confirm the existing issue matching the full plugin suite startup and relation-index failures | 1 |
| read-by | [agent:bob-cli-h8.1--2][19] | Verify the scoped plugin-test fix and current state before closing under bob-cli-h8.1 | 3 |
| read-by | [agent:bob-cli-h8.land][20] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:bob-cli-k3.7.1.1][21] | Judge whether the startup-storm 3-scan failure duplicates this closed startup-test bead | 1 |
| read-by | [agent:bob-cli-lj.4--1][22] | Verify tracking for the clean-base note-ready startup storm assertion | 2 |
| read-by | [agent:bob-cli-lm.2][23] | Check whether the clean-base startup-storm failure is already tracked | 1 |
| read-by | [agent:bt--1][24] | Confirm whether the isolated startup failures share this bead's onLayoutReady test-double cause | 2 |
| read-by | [agent:research.3b.cdx][25] | Recheck final selected task statuses before writing ranked report | 2 |
| read-by | [agent:research.3b.grk][26] | Rank high-impact ready task beads and check overlap with live epics | 2 |
| read-by | [agent:research.3b.mus][27] | research top beads needs mac build, ledger, and alert bead details | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.16h.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bf.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-eq.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-eq.4/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-es.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ez.6/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-f9.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.8/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fk.5/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.4/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.8.1.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.2/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.3.1.1/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-g1.3/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gn.land.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.1.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k3.7.1.1/README.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lj.4.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lm.2/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bt.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[27]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
