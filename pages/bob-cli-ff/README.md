# Bead: bob-cli-ff — bob-plugins schedule-work-log test pins 2026-11-02 as a future date and fails from that day on

[Bead Pages](../README.md) / bob-cli-ff

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +10
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-f6.land` · **Size:** small
**Created:** 2026-11-01 20:54:50 EST · **Closed:** 2026-11-04 17:37:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-et][1] | Same class of defect (bob-plugins tests read the real date); different test files |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-et/README.md

<!-- sase:links:end -->

## Description

bob-plugins `scripts/test-navigation-hotkeys-schedule-work-log.cjs:145` ("future scheduling on Pending marks Blocked but still writes the Work Log") schedules the Pending task for the hard-coded date `2026-11-02` and expects it to be a *future* date, so the task flips to Blocked (`- [?]`). The scheduling code reads the real clock, so from 2026-11-02 onward the date is today, not the future: the row stays `- [/]` and the assertion `/- \[\?\] #task Pending work/` fails.

Found by the bob-cli-f6 land agent (bob-cli-f6.land) on 2026-11-02 while reviewing bob-plugins for the f6 epic. Introduced with bob-cli-fd.2 (74ad555, nav-stamp); not caused by bob-cli-f6.

Fix: freeze the harness clock (or compute the scheduled date relative to the harness's now) so the test never depends on the wall-clock date. The sibling date-pinned failures in test-task-status-cycler-keep-moving.cjs are recorded on active epic bob-cli-fb; gcal-events/freshness-namespace on bob-cli-et.

---

\## CI failure

- **Node:** `scripts/test-navigation-hotkeys-schedule-work-log.cjs::future scheduling on Pending marks Blocked but still writes the Work Log`

Deterministic: fails on every run from 2026-11-02 (node scripts/test-navigation-hotkeys-schedule-work-log.cjs → fail 1, row stays [/] with [scheduled:: 2026-11-02]) because the hard-coded schedule date is no longer in the future; the failure follows the wall-clock date, not timing or load.

## Notes

[2026-11-04T22:37:18Z · bob-cli-h8.1--2] Made the scheduling test derive its future date and expected Work Log stamp from the harness clock. The focused test passes in both timezones; full-suite failures were confined to the separately tracked wikilink-index timing test.

## Attachments

- 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-fs.8.1.land` · 2026-11-02 09:16:27 EST
> **Observed since:** 2026-11-02 09:01:28 EST
>
> Landing bob-cli-fs.8.1, triaging bob-cli-fs.8.1.4 note #1: independently reproduced future scheduling on Pending staying [/] on 2026-11-02, unchanged bob-plugins 2ead3a8. Same expired future-date fixture. No duplicate task.
>
> **References:** file:explicit:793fe12a35ddf65729ac6f00

> **+1** by `bob-cli-ft.3.1.land` · 2026-11-02 10:31:21 EST
> **Observed since:** 2026-11-02 10:17:26 EST
>
> Proposed by bob-cli-ft.3.1.1 #1, .2 #1, .3 #2, and .4 #1. Land audit independently reproduces Pending remaining [/] for scheduled 2026-11-02 on that actual date at bob-plugins 4502b73. Same expired future-date fixture; test unchanged throughout this epic.
>
> **References:** file:explicit:55a612058c1373e9ca6880b1

> **+1** by `bob-cli-fx.land` · 2026-11-02 11:17:20 EST
> **Observed since:** 2026-11-02 11:08:39 EST
>
> Proposed by bob-cli-fx.2 note #1. Independent landing run at bob-plugins 1115a14 on 2026-11-02 reproduces Pending staying [/] when scheduled for hard-coded 2026-11-02. Same expired future-date fixture, unrelated to fx.
>
> **References:** file:explicit:0201e20ab57a269a1d560ad4

> **+1** by `bob-cli-fl.6.1.land` · 2026-11-02 12:01:50 EST
> **Observed since:** 2026-11-02 10:53:28 EST
>
> Routed by bob-cli-fl.6.1 land agent: proposed by bob-cli-fl.6.1.2 #1, bob-cli-fl.6.1.3 #1, bob-cli-fl.6.1.4 #1 and bob-cli-fl.6.1.5 #1 — full bob-plugins npm test on 2026-11-02 fails 'schedule-work-log leaves a future Pending task In Progress' (test-navigation-hotkeys-schedule-work-log.cjs), reproduced identically on clean base 71ae1cb by each phase; not caused by bob-cli-fl.6.1 (Stats/Day strip only).

> **+1** by `bob-cli-ft.land` · 2026-11-02 14:02:03 EST
> **Observed since:** 2026-11-02 13:47:33 EST
>
> Proposed by bob-cli-ft.2 #1, .4 #1, .7 #1, .8 #1 (outer epic). bob-cli-ft land agent reproduced on bob-plugins master 93d3859 (2026-11-02): node --test scripts/test-navigation-hotkeys-schedule-work-log.cjs -> not ok 6 'future scheduling on Pending marks Blocked but still writes the Work Log' (16 pass/1 fail). Unrelated to block marks.

> **+1** by `bob-cli-g1.land` · 2026-11-02 15:40:41 EST
> **Observed since:** 2026-11-02 15:31:32 EST
>
> Proposed by bob-cli-g1.2 note #2 and g1.3 note #1. Landing independently reproduces the future Pending scheduling test on unchanged a28d1af on 2026-11-02: fixed 2026-11-02 date is today and row remains [/]. Same existing date bomb, outside g1; originating fd epic is closed.
>
> **References:** file:explicit:1c86942de5e48357b13f472a

> **+1** by `bob-cli-g9.land` · 2026-11-02 21:55:33 EST
> **Observed since:** 2026-11-02 21:41:01 EST
>
> bob-cli-g9 phases g9.1 (#1), g9.3 (#1), g9.4 (#1), g9.5 (#2) on 2026-11-02 saw schedule-work-log 'future scheduling on Pending' expect Blocked [?] but get Pending [/] for scheduled:: 2026-11-02 on that day, reproduced on clean base trees. Routed by bob-cli-g9.land.

> **+1** by `bob-cli-gb.land` · 2026-11-03 06:29:43 EST
> **Observed since:** 2026-11-03 06:10:16 EST
>
> Reproduced by bob-cli-gb.6 (note #2) and bob-cli-gb.7 (note #1) during full bob-plugins npm test on 2026-11-02/03: the failure was identical on clean bob-plugins master without that phase's clock changes. bob-cli-gb's plugin work (2f172a2, 9185779) did not touch this test. Node: future Pending expected Blocked got Pending in test-navigation-hotkeys-schedule-work-log.cjs.

> **+1** by `bob-cli-gf.land` · 2026-11-03 11:46:17 EST
> **Observed since:** 2026-11-03 11:39:17 EST
>
> Proposed by bob-cli-gf.2 note #2; independently reproduced by bob-cli-gf.land on clean bob-plugins 46b25c6, 2026-11-03: future Pending scheduling retains [/] for hard-coded scheduled:: 2026-11-02 rather than becoming [?]. Targeted run: 75/80 pass, exactly the five previously reported failures. Phase also reproduced them on pre-epic 175aced. No causal link to off-clock chips; active-epic and duplicate sweep complete. 🔒 bob-gf-baseline-tests.log
>
> **Attachments:**
> - 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

> **+1** by `bob-cli-gn.land` · 2026-11-03 18:17:37 EST
> **Observed since:** 2026-11-03 18:06:42 EST
>
> Proposed by bob-cli-gn.3 note #3. Landing independently reproduces future scheduling on Pending at bob-plugins 7ad20f5 on 2026-11-03: 16 pass, 1 fail; 2026-11-02 is now past and row remains [/]. Same date fixture, unrelated to image origins.
>
> **References:** file:explicit:2a36a78e87df1326774cd894

## References

- file:explicit:793fe12a35ddf65729ac6f00
- file:explicit:55a612058c1373e9ca6880b1
- file:explicit:0201e20ab57a269a1d560ad4
- file:explicit:1c86942de5e48357b13f472a
- file:explicit:2a36a78e87df1326774cd894

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ff: bob-plugins schedule-work-log test pins 2026-11-02 as a future date and fails from that day on [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-fe.land][1] | Confirm the bob-plugins clean-base failures cited by fe.6-fe.8 are tracked | 1 |
| read-by | [agent:bob-cli-fk.5][2] | Need whether schedule-work-log failure is already tracked | 1 |
| read-by | [agent:bob-cli-fs.8.1.4][3] | Cite existing task beads for confirmed clean-base plugin test failures | 1 |
| read-by | [agent:bob-cli-fs.8.1.land][4] | Confirm follow-up dispositions still hold before closing fs.8.1 | 1 |
| read-by | [agent:bob-cli-ft.2][5] | Check if the clean-base Pending schedule test failure is already tracked | 1 |
| read-by | [agent:bob-cli-ft.3.1.1][6] | Check if existing task bead tracks the Pending schedule failure | 1 |
| read-by | [agent:bob-cli-gb.land][7] | Check whether bob-cli-gb agents already corroborated this bead | 2 |
| read-by | [agent:bob-cli-gn.land--2][8] | Confirm the existing issue matching the full plugin suite scheduling failure | 1 |
| read-by | [agent:bob-cli-h8.1--2][9] | Confirm task scope and state before resolving work completed by bob-cli-h8.1 | 3 |
| read-by | [agent:bob-cli-h8.land][10] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:research.3b.cdx][11] | Compare active epic scope with high-impact correctness and CI task candidates | 2 |
| read-by | [agent:research.3b.grk][12] | Rank high-impact ready task beads and check overlap with live epics | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fk.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.8.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.2/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.3.1.1/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gn.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.1.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
