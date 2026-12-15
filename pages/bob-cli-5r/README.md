# Bead: bob-cli-5r — Freeze the scheduling clock in navigation picker-single P2 roll tests

[Bead Pages](../README.md) / bob-cli-5r

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5p.land.md) · **Size:** small
**Created:** 2026-10-08 12:16:56 EDT · **Closed:** 2026-10-23 17:16:51 EDT

## Description

Proposed by bob-cli-5p.2 note #1 and bob-cli-5p.3 note #2. On bob-plugins master 9233b0cb717b3d09ba2de3da60a1eeb4528e4a22 (2026-10-08), node --test scripts/test-navigation-roll-decay.cjs fails exactly two nodes:
- picker-single Ctrl+Enter rolls a P2 task in one undo group (line 2073; assertion line 2087)
- picker-single opens on scheduled so Ctrl+Enter rolls with no navigation (line 2097; assertion line 2113)
Both expect [?] but get [ ] on a scheduled 2026-10-08 task; the date and Schedule Log otherwise match. Full isolated file: 53 passed, 2 failed. An unchanged-tree focused rerun also fails both. Evidence snapshot: file:explicit:d973ed74834aac4768839e70. Both phase reporters reproduced on their clean base. git diff 9233b0c^ 9233b0c -- plugins/bob-navigation-hotkeys scripts/test-navigation-roll-decay.cjs is empty, so the failure is not caused by RECURRING.

Root cause: createRollPickerHarness fixes the recommendation/preview baseDate to 2026-09-30 but does not freeze the scheduling writer's wall clock. applyRecommendedRollWrite in src/390-picker-roll-write.js calls setBulletPropertyValue without options.today; src/580-plugin-properties-and-dependency-edit.js uses new Date() when options.today is absent. With the real date now 2026-10-08, the recommended schedule is due today and correctly remains Ready [ ] instead of Blocked [?]. Correct the test harness to provide one coherent frozen clock to recommendation and writer, preserving production's live-clock behavior. Test before, on, and after the scheduled day, using scoped clock restoration; do not simply change the expected checkbox to match the day the tests happen to run.

Size small: one test harness clock seam, two failures with the same cause. No active epic owns this cause: bob-cli-5p adds RECURRING overlay/nav behavior; bob-cli-28 and bob-cli-3j own unrelated capture/completion work.

---

\## CI failure

- **Node:** `scripts/test-navigation-roll-decay.cjs::picker-single Ctrl+Enter rolls a P2 task in one undo group; scripts/test-navigation-roll-decay.cjs::picker-single opens on scheduled so Ctrl+Enter rolls with no navigation`

Proposed by bob-cli-5p.2 note #1 and bob-cli-5p.3 note #2. On bob-plugins master 9233b0cb717b3d09ba2de3da60a1eeb4528e4a22 (2026-10-08), node --test scripts/test-navigation-roll-decay.cjs fails exactly two nodes:
- picker-single Ctrl+Enter rolls a P2 task in one undo group (line 2073; assertion line 2087)
- picker-single opens on scheduled so Ctrl+Enter rolls with no navigation (line 2097; assertion line 2113)
Both expect [?] but get [ ] on a scheduled 2026-10-08 task; the date and Schedule Log otherwise match. Full isolated file: 53 passed, 2 failed. An unchanged-tree focused rerun also fails both. Evidence snapshot: file:explicit:d973ed74834aac4768839e70. Both phase reporters reproduced on their clean base. git diff 9233b0c^ 9233b0c -- plugins/bob-navigation-hotkeys scripts/test-navigation-roll-decay.cjs is empty, so the failure is not caused by RECURRING.

Root cause: createRollPickerHarness fixes the recommendation/preview baseDate to 2026-09-30 but does not freeze the scheduling writer's wall clock. applyRecommendedRollWrite in src/390-picker-roll-write.js calls setBulletPropertyValue without options.today; src/580-plugin-properties-and-dependency-edit.js uses new Date() when options.today is absent. With the real date now 2026-10-08, the recommended schedule is due today and correctly remains Ready [ ] instead of Blocked [?]. Correct the test harness to provide one coherent frozen clock to recommendation and writer, preserving production's live-clock behavior. Test before, on, and after the scheduled day, using scoped clock restoration; do not simply change the expected checkbox to match the day the tests happen to run.

Size small: one test harness clock seam, two failures with the same cause. No active epic owns this cause: bob-cli-5p adds RECURRING overlay/nav behavior; bob-cli-28 and bob-cli-3j own unrelated capture/completion work.

## Notes

[2026-10-23T21:16:51Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-plugins a42f45d (2026-10-12). applyRecommendedRollWrite passes today: this.valueBaseDate (390-picker-roll-write.js:426,488), and the writer honours options.today (570-plugin-link-roll-and-schedule.js:669). The last +1 predates the fix.

## +1 Evidence

> **+1** by `bob-cli-5w.land` · 2026-10-09 15:50:50 EDT
> **Observed since:** 2026-10-09 15:42:31 EDT
>
> Corroboration relayed from bob-cli-5w.6 #3, .7 #1, .8 #4, .9 #3, .10 #3, .11 #4: two picker-single P2 roll tests expect [?] on 2026-10-08 while wall-clock scheduling now produces [ ]. All reported clean-base reproduction. Successor commits do not modify the roll-decay harness or scheduling writer. Same clock mismatch; no new failure run claimed by lander.

> **+1** by `bob-cli-5y.land` · 2026-10-09 22:38:34 EDT
> **Observed since:** 2026-10-09 22:19:52 EDT
>
> Independent repro by bob-cli-5y.land on bob-plugins master fa3d427 (2026-10-09 ~22:30 EDT): node scripts/test-navigation-roll-decay.cjs -> 53 pass, 2 fail (tests 33 and 34, picker-single P2 roll expects [?] got [ ] on scheduled 2026-10-08). Also proposed independently by bob-cli-5y.3 note #3 and bob-cli-5y.6 note #3 on their clean bases. Blocks a green npm test for every bob-plugins change, including the bob-cli-5y landing tale.

> **+1** by `bob-cli-6l.5.1.land` · 2026-10-11 16:41:13 EDT
> **Observed since:** 2026-10-11 16:24:45 EDT
>
> Reproduced on bob-plugins master fa7db2f during the bob-cli-6l.5.1 landing, proposed by bob-cli-6l.5.1.2 and bob-cli-6l.5.1.3. `node --test --test-name-pattern picker-single scripts/test-navigation-roll-decay.cjs` is 18 passed, 2 failed: picker-single Ctrl+Enter rolls a P2 task in one undo group (line 2073) and picker-single opens on scheduled so Ctrl+Enter rolls with no navigation (line 2097). Both still expect [?] and get [ ] on scheduled 2026-10-08. Same defect as this task; Stats code does not touch the roll writer.

## References

- file:explicit:d973ed74834aac4768839e70

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5r: Freeze the scheduling clock in navigation picker-single P2 roll tests [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-6l.1][1] | Check whether a clean-base plugin test failure is already tracked | 2 |
| read-by | [agent:bob-cli-6l.5.1.2][2] | Need to confirm whether existing task tracks picker date-sensitive failures | 1 |
| read-by | [agent:bob-cli-6l.5.1.land][3] | Need status and scope to triage Stats landing follow-ups | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.5.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.5.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
