# Bead: bob-cli-pm — period-notes stub-fill test reads the real date and fails once 2026-W47 is past

[Bead Pages](../README.md) / bob-cli-pm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pf.1.1.land` · **Size:** small
**Created:** 2026-11-22 21:06:22 EST · **Closed:** 2026-11-24 09:31:46 EST

## Description

Proposed by bob-cli-pf.1.1.5 (note #1, PROPOSED FOLLOW-UP) and triaged by the
bob-cli-pf.1.1 land agent. Not caused by epic bob-cli-pf.1.1: neither the test nor
`292b-plugin-period-notes.js` / `296f-plugin-nav-groups-api.js` changed in that epic.

\## What fails

Repo: bob-plugins (linked), master c8deb534.
`node --test scripts/test-ledger-tools-period-notes.cjs` fails 16/17 every run from
2026-11-23 on:

    ✖ a stubbed period note is filled once through ensure -d; bob scaffolds never cascade
    expected spawns [["periods","ensure","-q","-f","json","-d","2026-11-16"]], actual []

\## Root cause

The test stubs `2026/2026-W47.md` and expects `periodNotesFillStub` to spawn
`bob periods ensure -d 2026-11-16`. The fill routes through
`periodNotesEnsureForPath`, whose pre-adoption guard calls
`navGroupsPathIsPreAdoption(path)`. That reads the real date through
`navGroupsTodayText()` (`296f-plugin-nav-groups-api.js:43`), so once W47 ends
(2026-11-22) the harness treats W47 as a pre-adoption past target and refuses
without spawning.

\## Why it is not a flake

Deterministic: it fails on every isolated run on today's date. With `Date` pinned
to 2026-11-18 by a `--require` preload, the unchanged file passes 17/17.

\## Fix

Pin the harness clock in this test, for example set
`harnessed.plugin.navGroupsTodayOverride = "2026-11-18"` (the existing override hook),
or use a fixture week relative to a fixed today. Keep the "fill once, scaffolds never
cascade" assertions unchanged. Same family as the closed date-pinning fixes
bob-cli-ff and bob-cli-et.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-period-notes.cjs::a stubbed period note is filled once through ensure -d; bob scaffolds never cascade`

Fails on every isolated run from 2026-11-23 (16/17); passes 17/17 with Date pinned to 2026-11-18, so it is a real-clock dependence, not load.

## Notes

[2026-11-24T14:31:46Z · bob-cli-pf.land] Fixed by bob-plugins a7c91350 (bob-cli-pf.4.1.3), which applied exactly this task's prescribed fix: scripts/test-ledger-tools-period-notes.cjs now sets harnessed.plugin.navGroupsTodayOverride = "2026-11-22" before the stub fill, so the W47 stub is no longer treated as a pre-adoption past target by the real clock. Verified by the bob-cli-pf land agent on 2026-11-24 at bob-plugins b1413ba9: node --test scripts/test-ledger-tools-period-notes.cjs passes 17/17 (0 fail) with today's real date past W47. The bob-cli-pf.4.1 land note #1 had already recorded this as fixed but left the task ready.

## +1 Evidence

> **+1** by `bob-cli-on.11.1.7.land` · 2026-11-23 00:42:24 EST
> **Observed since:** 2026-11-23 00:24:54 EST
>
> Independent reproduction 2026-11-23 in bob-cli-on.11.1.7 mixed-undo tale workspace bob-cli_11. Isolated: node --test scripts/test-ledger-tools-period-notes.cjs in opened bob-plugins at e1ed13f plus dirty cycler mixed-undo work (period-notes files unchanged). Expected spawn [[periods,ensure,-q,-f,json,-d,2026-11-16]], actual []. Full npm test failed the same node. Matches navGroupsPathIsPreAdoption treating W47 as past after 2026-11-22. Not a flake; date-pin CI.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pm: period-notes stub-fill test reads the real date and fails once 2026-W47 is past [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-pf.land][1] | Check whether bob-cli-pm was fixed by pf.4.1.3 commit a7c91350 before noting it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.land/README.md

<!-- sase:referenced-by:end -->
