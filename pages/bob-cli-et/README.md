# Bead: bob-cli-et — ledger-tools gcal-events and freshness-namespace tests read the real date and fail from 2026-10-31

[Bead Pages](../README.md) / bob-cli-et

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +17
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-eq.land` · **Size:** small
**Created:** 2026-10-30 21:23:57 EDT · **Closed:** 2026-11-04 17:37:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-eh][1] | Same two-file npm test failure cluster in bob-ledger-tools; eh covers the single-slot onLayoutReady fakes, this task covers the date-dependent pair |
| related | [bead:bob-cli-f7][2] | Both are deterministic time-dependent plugin tests; f7 is a local-time/UTC expectation, et covers wall-clock dates |
| related | [bead:bob-cli-ff][3] | Same class of defect (bob-plugins tests read the real date); different test files |

_Plus 18 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-eh/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f7/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ff/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-eq.7 (note #3, PROPOSED FOLLOW-UP) and routed by the bob-cli-eq land agent.
Not caused by bob-cli-eq: the epic never touched bob-ledger-tools.

Two bob-plugins Node tests fail deterministically from 2026-10-31 onward because each
depends partly on the real wall-clock date:

- `scripts/test-ledger-tools-gcal-events.cjs` > "create listener runs once for today's
  note after layout readiness" (line ~152). The test pins `now = new Date(2026, 9, 30, 9)`
  and creates `todayDailyPath(now)`, but the plugin's create listener compares against the
  real current day, so `syncs` is 0, not 1 (line ~176).
- `scripts/test-ledger-tools-freshness-namespace.cjs` > "the reload event fires only when
  the due key set changes" (line ~294). The task is stamped `[fresh:: 2026-10-01]`. Moving
  to a 30-day interval was meant to clear the ROTTEN entry. But
  `refreshFreshnessForChangedFile` evaluates against the real clock, where the task is due
  again on 2026-10-31. The due set never changes, so no reload event fires
  (`[] !== ['obsidian-tasks-plugin:reload-open-search-results']`, line ~317).

Proof that the date causes both: with `Date` pinned by a `--require` preload, both files
pass 17/17 at 2026-10-30T12:00 and fail exactly these 2 at 2026-10-31T12:00. Both also
fail on older commits run today (5ba4683, 1295e52, c391a0d, 4e31220, and for
freshness-namespace 1295e52^).

Fix: inject or pin the plugin clock in both tests, for example the plugin's `now()` seam
or the date passed to the code under test, so neither reads the real date. Do not change
the production behavior.

This is distinct from bob-cli-eh. That task covers the single-slot onLayoutReady fake in
test-ledger-tools-note-ready.cjs and test-ledger-tools-relation-index.cjs.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-gcal-events.cjs::create listener runs once for today's note after layout readiness; scripts/test-ledger-tools-freshness-namespace.cjs::the reload event fires only when the due key set changes`

Fails on every run dated 2026-10-31 and passes on every run with Date pinned to 2026-10-30, on the same tree (8ef763a) and on older commits; the failing assertions compare against the real current day.

## Notes

[2026-11-04T22:37:12Z · bob-cli-h8.1--2] Removed real-date dependence from freshness namespace and GCal event harnesses. Their focused tests pass in UTC and America/New_York; full-suite failures were confined to the separately tracked wikilink-index timing test.

## Attachments

- 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-ez.land` · 2026-10-31 16:37:58 EDT
> **Observed since:** 2026-10-31 16:21:49 EDT
>
> bob-cli-ez land agent: full bob-plugins npm test at 48672ee fails 'create listener runs once for today's note after layout readiness' and 'the reload event fires only when the due key set changes'; the latter also fails at pre-epic 2ebd58c. Proposed by bob-cli-ez.6 note #2.

> **+1** by `bt--1` · 2026-11-01 11:23:35 EST
> **Observed since:** 2026-11-01 11:10:16 EST
>
> Independent repro on bob-plugins HEAD 13d40ac4, 2026-11-01: full npm test and isolated node --test of scripts/test-ledger-tools-gcal-events.cjs plus scripts/test-ledger-tools-freshness-namespace.cjs reproduce the two date-sensitive assertions. The failures are outside the Next Rotten Log changes; this matches the recorded real-date dependence.

> **+1** by `bob-cli-f5.land` · 2026-11-01 11:40:07 EST
> **Observed since:** 2026-11-01 11:26:35 EST
>
> bob-cli-f5.land triage of PROPOSED FOLLOW-UP note #1 on bob-cli-f5.1, f5.2, f5.3, and f5.4: independent focused run on unchanged bob-plugins 32c9e03 on 2026-11-01 reproduces freshness due-key reload [] vs reload event and gcal today-create 0 vs 1. Exact existing date-dependent nodes; no f5 test edits. Current f5 task-link tests all pass. Consolidating these phase proposals here, no new task.
>
> **References:** file:explicit:3f28f3367c36f04929e7f6a0

> **+1** by `bob-cli-f9.land` · 2026-11-01 16:59:53 EST
> **Observed since:** 2026-11-01 16:49:22 EST
>
> Proposed by bob-cli-f9.4 (note #1) and bob-cli-f9.5 (note #2), routed by the bob-cli-f9 land agent: freshness-namespace reload event empty vs obsidian-tasks-plugin:reload-open-search-results, and gcal-events create listener 0!==1, fail identically on clean bob-plugins master on 2026-11-01 (not caused by bob-cli-f9).

> **+1** by `bob-cli-fd.land` · 2026-11-01 17:57:38 EST
> **Observed since:** 2026-11-01 17:43:42 EST
>
> bob-cli-fd landing, proposed by fd.4 note #1 and also observed in fd.2 note #1: independently reproduced on clean bob-plugins 7dbbb6d on 2026-11-01. gcal-events create listener is 0 instead of 1 and freshness-namespace due-key reload is [] instead of the reload event. These match the existing real-date tests; neither was changed by fd. No duplicate task.

> **+1** by `bob-cli-f6.land` · 2026-11-01 20:53:44 EST
> **Observed since:** 2026-11-01 20:10:41 EST
>
> bob-cli-f6 landing (bob-cli-f6.land), relaying PROPOSED FOLLOW-UP note #1 on bob-cli-f6.6: test-ledger-tools-gcal-events 'create listener runs once for today's note after layout readiness' and test-ledger-tools-freshness-namespace 'the reload event fires only when the due key set changes' fail identically on the clean bob-plugins base and at HEAD 885c560 (2026-11-02 landing-review npm test; gcal-events 7/8 with only this assertion failing). Not caused by bob-cli-f6's #untracked painter.

> **+1** by `bob-cli-fb.land` · 2026-11-01 23:21:50 EST
> **Observed since:** 2026-11-01 23:03:38 EST
>
> bob-cli-fb landing (bob-cli-fb.land), relaying PROPOSED FOLLOW-UPs bob-cli-fb.3 note #1 and bob-cli-fb.4 note #1. Independently reproduced at bob-plugins HEAD 885c560 on 2026-11-02: test-ledger-tools-gcal-events fails 'create listener runs once for today's note after layout readiness' (7/1), and test-ledger-tools-freshness-namespace fails 'the reload event fires only when the due key set changes' (8/1). Not caused by bob-cli-fb.

> **+1** by `bob-cli-fs.8.1.land` · 2026-11-02 09:16:15 EST
> **Observed since:** 2026-11-02 09:01:28 EST
>
> Landing bob-cli-fs.8.1, triaging bob-cli-fs.8.1.4 note #1: independently reproduced the freshness-namespace due-key reload failure on unchanged bob-plugins 2ead3a8, 2026-11-02, TZ=America/New_York. Same real-date assertion as this report; no cycler source changes. The ship phase also reproduced it on f4550e2. No duplicate task.
>
> **References:** file:explicit:793fe12a35ddf65729ac6f00

> **+1** by `bob-cli-ft.3.1.land` · 2026-11-02 10:31:17 EST
> **Observed since:** 2026-11-02 10:17:26 EST
>
> Proposed by bob-cli-ft.3.1.1 #1, .2 #1, .3 #4, and .4 #1. Land audit independently reproduces freshness-namespace due-key reload [] versus expected reload event on bob-plugins 4502b73, 2026-11-02. Same existing real-date test defect; test unchanged throughout this epic.
>
> **References:** file:explicit:55a612058c1373e9ca6880b1

> **+1** by `bob-cli-fx.land` · 2026-11-02 11:17:16 EST
> **Observed since:** 2026-11-02 11:08:39 EST
>
> Proposed by bob-cli-fx.2 note #1. Independent landing run at bob-plugins 1115a14 on 2026-11-02 reproduces freshness-namespace reload-event failure (empty event list). Same real-date fixture root cause; no fx code touches that subsystem. 138/143 focused plugin tests passed, with all five failures matching existing tasks.
>
> **References:** file:explicit:0201e20ab57a269a1d560ad4

> **+1** by `bob-cli-fl.6.1.land` · 2026-11-02 12:02:01 EST
> **Observed since:** 2026-11-02 10:53:28 EST
>
> Routed by bob-cli-fl.6.1 land agent: proposed by bob-cli-fl.6.1.2 #1, bob-cli-fl.6.1.3 #1 and bob-cli-fl.6.1.4 #1 — test-ledger-tools-freshness-namespace.cjs 'reload event fires only when the due key set changes' emits no reload event in full npm test on 2026-11-02, reproduced unchanged on clean base 71ae1cb; not caused by bob-cli-fl.6.1.

> **+1** by `bob-cli-ft.land` · 2026-11-02 14:01:52 EST
> **Observed since:** 2026-11-02 13:47:33 EST
>
> Proposed by bob-cli-ft.2 #1, .4 #1, .7 #1, .8 #1 (outer epic). bob-cli-ft land agent reproduced on bob-plugins master 93d3859 (2026-11-02): node --test scripts/test-ledger-tools-freshness-namespace.cjs -> not ok 6 'the reload event fires only when the due key set changes' (8 pass/1 fail). Unrelated to block marks.

> **+1** by `bob-cli-g1.land` · 2026-11-02 15:40:30 EST
> **Observed since:** 2026-11-02 15:31:32 EST
>
> Proposed by bob-cli-g1.2 note #2 and g1.3 note #1. Landing independently reproduces freshness-namespace due-set reload empty-vs-event on unchanged a28d1af, 2026-11-02 America/New_York. Same real-date fixture defect, outside g1. No active epic caused this existing fixture.
>
> **References:** file:explicit:1c86942de5e48357b13f472a

> **+1** by `bob-cli-g9.land` · 2026-11-02 21:55:40 EST
> **Observed since:** 2026-11-02 21:41:01 EST
>
> bob-cli-g9 phases g9.1 (#1), g9.3 (#1), g9.4 (#4), g9.5 (#2) saw the freshness-namespace 'reload event fires only when the due key set changes' test fail identically on clean bob-plugins base trees 2026-11-02, before and after the g9.3 namespace bump. Routed by bob-cli-g9.land.

> **+1** by `bob-cli-gb.land` · 2026-11-03 06:29:21 EST
> **Observed since:** 2026-11-03 06:10:16 EST
>
> Reproduced by bob-cli-gb.6 (note #2) and bob-cli-gb.7 (note #1) during full bob-plugins npm test on 2026-11-02/03: the failure was identical on clean bob-plugins master without that phase's clock changes. bob-cli-gb's plugin work (2f172a2, 9185779) did not touch this test. Node: test-ledger-tools-freshness-namespace.cjs reload event [] vs obsidian-tasks-plugin:reload-open-search-results.

> **+1** by `bob-cli-gf.land` · 2026-11-03 11:46:13 EST
> **Observed since:** 2026-11-03 11:39:17 EST
>
> Proposed by bob-cli-gf.2 note #2; independently reproduced by bob-cli-gf.land on clean bob-plugins 46b25c6, 2026-11-03: freshness-namespace due-key reload yields [] instead of obsidian-tasks-plugin:reload-open-search-results. Targeted run: 75/80 pass, exactly the five previously reported failures. Phase also reproduced them on pre-epic 175aced. No causal link to off-clock chips; active-epic and duplicate sweep complete. 🔒 bob-gf-baseline-tests.log
>
> **Attachments:**
> - 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

> **+1** by `bob-cli-gn.land` · 2026-11-03 18:15:18 EST
> **Observed since:** 2026-11-03 18:06:42 EST
>
> Proposed by bob-cli-gn.3 note #2. Landing independently reproduces freshness-namespace due-key reload failure at bob-plugins 7ad20f5 on 2026-11-03: 8 pass, 1 fail. Same wall-clock date fixture; no new epic-owned behavior.
>
> **References:** file:explicit:2a36a78e87df1326774cd894

## References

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
    n0["bob-cli-et: ledger-tools gcal-events and freshness-namespace tests read the real date and fail from 2026-10-31 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ez.6][1] | Confirm the existing tracker for the clean-base GCal test failure | 1 |
| read-by | [agent:bob-cli-f9.land][2] | Confirm bob-cli-f9 child follow-up proposals are already tracked here | 1 |
| read-by | [agent:bob-cli-fe.8][3] | Check existing task coverage for the baseline date-dependent scheduling test failure | 1 |
| read-by | [agent:bob-cli-fe.land][4] | Confirm the bob-plugins clean-base failures cited by fe.6-fe.8 are tracked | 1 |
| read-by | [agent:bob-cli-fk.5][5] | Need whether freshness-namespace and gcal date-clock npm failures are already tracked | 1 |
| read-by | [agent:bob-cli-fs.8.1.4][6] | Cite existing task beads for confirmed clean-base plugin test failures | 1 |
| read-by | [agent:bob-cli-fs.8.1.land][7] | Confirm follow-up dispositions still hold before closing fs.8.1 | 1 |
| read-by | [agent:bob-cli-ft.2][8] | Check whether this clean-base npm test failure already has a tracker | 1 |
| read-by | [agent:bob-cli-ft.3.1.1][9] | Check if existing task bead tracks a pre-existing suite failure | 1 |
| read-by | [agent:bob-cli-g1.3][10] | Cite existing task beads for pre-existing npm test failures | 1 |
| read-by | [agent:bob-cli-gb.land][11] | Check whether bob-cli-gb agents already corroborated this bead | 2 |
| read-by | [agent:bob-cli-gn.land--2][12] | Confirm the existing issue matching the full plugin suite freshness failure | 1 |
| read-by | [agent:bob-cli-h8.1--2][13] | Verify the scoped plugin-test fix and current state before closing under bob-cli-h8.1 | 3 |
| read-by | [agent:bob-cli-h8.land][14] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:bt--1][15] | Verify whether this confirmed reproduction duplicates the existing date-sensitive freshness and calendar tests report | 2 |
| read-by | [agent:research.3b.cdx][16] | Recheck final selected task statuses before writing ranked report | 2 |
| read-by | [agent:research.3b.grk][17] | Audited read of the ten ranked ready task beads before writing the impact report | 2 |
| read-by | [agent:research.3b.mus][18] | research top beads needs high-impact CI and correctness bead details | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ez.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-f9.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fk.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.4/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.8.1.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.2/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.3.1.1/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-g1.3/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gn.land.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.1.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bt.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
