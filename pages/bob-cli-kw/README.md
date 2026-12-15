# Bead: bob-cli-kw — task-tag-marks 'session toggle and onload wiring' fails: bank-marks subscription dispatches an extra editor refresh on load

[Bead Pages](../README.md) / bob-cli-kw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-k3.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-k3.7.1.land.md) · **Size:** small
**Created:** 2026-11-12 10:37:51 EST · **Closed:** 2026-11-17 11:06:59 EST

## Description

\## What fails

Repo: bob-plugins (linked). On master 3dc30c7,
`node --test scripts/test-ledger-tools-task-tag-marks.cjs` fails
`session toggle and onload wiring` (line ~922): `assert.equal(dispatched.length, 1)`
gets 2. It fails every run, in isolation and in the full suite.

\## Root cause (confirmed)

Bisected over d94c6bb..master: d94c6bb, 9c79123, and 564f3c1 pass; 4e4a580
("feat(ledger-tools): decorate bank month rows in Live Preview and Reading view",
bob-cli-kd.6.1.4) is the first failing commit. A stack probe shows the extra dispatch
comes from `refreshBankMarks` (241p-plugin-bank-marks.js), which a synchronous
`apiBankSubscribe` callback calls during `plugin.onload()` (bankMarkEnsureMonthSubscription /
bankMarkWireEvents). The test's fake leaf counts every `cm.dispatch`, so the bank-marks
refresh lands before the explicit `refreshTaskTagMarkEditors()` call.

\## Fix options

Either (a) make the test count only task-tag refresh effects, or (b) make the bank-marks
subscription skip an editor dispatch while no bank month report or bank row is visible
(a wasted dispatch on every load). Keep the bank marks behavior from 4e4a580.

\## Reporters

PROPOSED FOLLOW-UP notes on bob-cli-k3.7.1.2 (#4), .3 (#2), .4 (#2), and .5 (#1); triaged
by the bob-cli-k3.7.1 land agent.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-task-tag-marks.cjs::session toggle and onload wiring`

Fails on every run, alone and in the full suite; bisected to first failing commit 4e4a580 and a stack probe identifies the extra dispatch from refreshBankMarks during onload.

## Notes

[2026-11-12T21:26:47Z · dq--1] Repair included in approved album-header follow-up dq--1: clear onload dispatches before the explicit refreshTaskTagMarkEditors call. Reproduced on clean 6050124 first, then task-tag/bracket/period test files passed 70/70 with the fix. Will land through sase_final with the album changes.

[2026-11-12T22:53:24Z · dq--3] The repair remains in the album-header changes awaiting SASE finalization; do not close until that commit lands. Full serial unit suite passed 6418 with one skip, focused three-file suite passed 70/70. Album rollout now completed without force, preserving the landed Schema Card build at a572162; all 11 plugin rows synced and 31 managed-file hashes matched before and after real Obsidian startup on Athena. Evidence: file:explicit:1e158a38d48049a8df1636ba.

[2026-11-12T23:04:38Z · bob-cli-kr.4.1.land] Landing triage for bob-cli-kr.4.1, proposed by .1 #1, .2 #1, .3 #1 and .4 #1: independently reproduced session toggle/onload 2 != 1 on 3ef045b (72/73 in task-tag/bracket-repeat/period-links; file:explicit:5b5c41bf3b75a57541e9c4e2). During the audit b6f3dd9 landed the dispatch-reset repair already described in your note #1. Rechecked its actual diff and reran task-tag/bracket-repeat/period-links/album-header: 98/98 pass. Declining a new task or reopening: the reproduction predates the landed fix; current tree is green for this node.

[2026-11-17T16:06:59Z · 1dh] Obsolete: bob-plugins b6f3dd9 (2026-11-12 22:59Z, after the last +1) resets `dispatched` before the explicit refresh; test-ledger-tools-task-tag-marks.cjs passes 41/41. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-kb.land--1` · 2026-11-12 11:37:12 EST
> **Observed since:** 2026-11-12 11:32:09 EST
>
> Independent reproduction on bob-plugins HEAD 6cee09c during the yank-flash full verification: both npm test and isolated node --test scripts/test-ledger-tools-task-tag-marks.cjs fail the same session toggle and onload wiring assertion at line 922 (expected one dispatch, saw two). The test and ledger-tools source are unchanged in this work; the extra bank-marks refresh occurs during plugin.onload, separate from the yank-flash plugin. This corroborates the existing confirmed failure and did not reproduce as a flake.

> **+1** by `bob-cli-ky.land` · 2026-11-12 16:49:22 EST
> **Observed since:** 2026-11-12 16:29:11 EST
>
> Corroborated from epic bob-cli-ky landing: phases bob-cli-ky.1, .2, .3, and .4 each proposed this as a follow-up (clean-base reproduction via stash+rebuild in .2; reproduces on committed main.js in .3). The bob-cli-ky lander reproduced it again on bob-plugins master 6050124: node --test scripts/test-ledger-tools-task-tag-marks.cjs -> not ok 11 'session toggle and onload wiring' (40 pass, 1 fail).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kw: task-tag-marks 'session toggle and onload wiring' fails: bank-marks subscription dispatches an extra editor refresh on load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-kb.land--2][1] | Corroborate unrelated task-tag-marks failure | 1 |
| read-by | [agent:bob-cli-kr.4.1.2--1][2] | Check whether the clean-base task-tag-marks test failure already has a tracker before recording it | 1 |
| read-by | [agent:bob-cli-kr.4.1.land][3] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-ky.land][4] | Phases ky.1-ky.4 cite bob-cli-kw as tracking the task-tag-marks failure; confirm status | 1 |
| read-by | [agent:dq--3][5] | Keep failure open until the verified assertion repair lands | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kb.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kr.4.1.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ky.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dq.md

<!-- sase:referenced-by:end -->
