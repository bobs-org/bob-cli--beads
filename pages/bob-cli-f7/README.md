# Bead: bob-cli-f7 — Keep inbox forced-check test assumes UTC when the notice uses local time

[Bead Pages](../README.md) / bob-cli-f7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-f5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-f5.land.md) · **Size:** small
**Created:** 2026-11-01 11:41:04 EST · **Closed:** 2026-11-04 17:37:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-et][1] | Both are deterministic time-dependent plugin tests; f7 is a local-time/UTC expectation, et covers wall-clock dates |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-et/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-f5.1 #1, bob-cli-f5.2 #1, bob-cli-f5.3 #1, and bob-cli-f5.4 #1; triaged by bob-cli-f5.land.

On clean bob-plugins 32c9e03248a03c1570f4dea6a29e7c8f6c15f130, scripts/test-ledger-tools-keep-inbox.cjs::forced check feedback follows the bob refresh result fails the rate-limited case in America/New_York: actual notice ends 12:30, expected 16:30. The fixture next_check_at is 2026-10-31T16:30:00Z, while production intentionally presents local time. The assertion hardcodes UTC. The entire file passes 33/33 with TZ=UTC on the unchanged tree. This is deterministic timezone dependence, not intermittent behavior under fixed TZ.

Root cause is the test at roughly lines 1020-1041, introduced before f5. No code in this file changed in a67b8cd^..32c9e03. Fix the test clock/timezone expectation deterministically and retain local-time production behavior. Verify at least UTC and America/New_York, keeping the substantive success/floor/backoff/busy cases. Small: one known test fixture mismatch; no production redesign.

Same-type/all-type searches and last-week task sweeps found no duplicate. bob-cli-et is a different real-date dependency in two other tests; bob-cli-eh is a different onLayoutReady fake problem. None of the 12 active epics caused this pre-existing Keep test defect.

Evidence: focused failures file:explicit:3f28f3367c36f04929e7f6a0; UTC control file:explicit:bb831eb0037472bbaee6798e.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-keep-inbox.cjs::forced check feedback follows the bob refresh result`

Deterministic under fixed TZ: America/New_York formats 12:30 from the UTC fixture while the assertion expects 16:30; unchanged TZ=UTC control passes all 33 tests.

## Notes

[2026-11-04T22:37:23Z · bob-cli-h8.1--2] Formatted the Keep notice's retry time using the same local clock convention as production. The focused test passes in UTC and America/New_York; full-suite failures were confined to the separately tracked wikilink-index timing test.

## +1 Evidence

> **+1** by `bob-cli-fs.8.1.land` · 2026-11-02 09:16:19 EST
> **Observed since:** 2026-11-02 09:01:28 EST
>
> Landing bob-cli-fs.8.1, triaging bob-cli-fs.8.1.4 note #1: independently reproduced forced-check notice actual 12:30 versus expected 16:30 on unchanged bob-plugins 2ead3a8 under America/New_York. Same UTC/local-time fixture mismatch; no epic-caused regression or new task.
>
> **References:** file:explicit:793fe12a35ddf65729ac6f00

> **+1** by `bob-cli-ft.3.1.land` · 2026-11-02 10:31:19 EST
> **Observed since:** 2026-11-02 10:17:26 EST
>
> Proposed by bob-cli-ft.3.1.1 #1, .2 #1, .3 #1, and .4 #1. Land audit independently reproduces forced-check notice 12:30 versus expected 16:30 on bob-plugins 4502b73 under America/New_York. Same existing UTC/local-time fixture error; test unchanged throughout this epic.
>
> **References:** file:explicit:55a612058c1373e9ca6880b1

> **+1** by `bob-cli-fx.land` · 2026-11-02 11:17:17 EST
> **Observed since:** 2026-11-02 11:08:39 EST
>
> Proposed by bob-cli-fx.2 note #1. Independent landing run at bob-plugins 1115a14 in America/New_York reproduces forced-check feedback actual 12:30 versus expected 16:30. Same UTC/local fixture mismatch, unrelated to MEET placement.
>
> **References:** file:explicit:0201e20ab57a269a1d560ad4

> **+1** by `bob-cli-ft.land` · 2026-11-02 14:01:56 EST
> **Observed since:** 2026-11-02 13:47:33 EST
>
> Proposed by bob-cli-ft.2 #1, .4 #1, .7 #1, .8 #1 (outer epic). bob-cli-ft land agent reproduced on bob-plugins master 93d3859 (2026-11-02): node --test scripts/test-ledger-tools-keep-inbox.cjs -> not ok 26 'forced check feedback follows the bob refresh result' (32 pass/1 fail). Unrelated to block marks.

> **+1** by `bob-cli-g1.land` · 2026-11-02 15:40:34 EST
> **Observed since:** 2026-11-02 15:31:32 EST
>
> Proposed by bob-cli-g1.2 note #2 and g1.3 note #1. Landing independently reproduces forced-check feedback actual 12:30 versus expected 16:30 on unchanged a28d1af under America/New_York. Same local-time/UTC fixture mismatch; outside g1 and not caused by another active epic.
>
> **References:** file:explicit:1c86942de5e48357b13f472a

> **+1** by `bob-cli-gn.land` · 2026-11-03 18:14:56 EST
> **Observed since:** 2026-11-03 18:06:42 EST
>
> Proposed by bob-cli-gn.3 note #1. Landing independently reproduces the forced-check notice UTC/local-time mismatch at bob-plugins 7ad20f5 on 2026-11-03, America/New_York: 32 pass, 1 fail. Same node and cause; image-origin changes do not touch this test.
>
> **References:** file:explicit:2a36a78e87df1326774cd894

## References

- file:explicit:3f28f3367c36f04929e7f6a0
- file:explicit:bb831eb0037472bbaee6798e
- file:explicit:793fe12a35ddf65729ac6f00
- file:explicit:55a612058c1373e9ca6880b1
- file:explicit:0201e20ab57a269a1d560ad4
- file:explicit:1c86942de5e48357b13f472a
- file:explicit:2a36a78e87df1326774cd894

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-f7: Keep inbox forced-check test assumes UTC when the notice uses local time [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-fs.8.1.4][1] | Cite existing task beads for confirmed clean-base plugin test failures | 1 |
| read-by | [agent:bob-cli-fs.8.1.land][2] | Confirm follow-up dispositions still hold before closing fs.8.1 | 1 |
| read-by | [agent:bob-cli-ft.2][3] | Check whether this clean-base npm test failure already has a tracker | 1 |
| read-by | [agent:bob-cli-ft.3.1.1][4] | Check if existing task bead tracks the keep-inbox failure | 1 |
| read-by | [agent:bob-cli-g1.3][5] | Cite existing task beads for pre-existing npm test failures | 1 |
| read-by | [agent:bob-cli-gn.land--2][6] | Confirm the existing issue matching the full plugin suite keep-inbox failure | 1 |
| read-by | [agent:bob-cli-h8.1--2][7] | Confirm task scope and state before resolving work completed by bob-cli-h8.1 | 3 |
| read-by | [agent:bob-cli-h8.land][8] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:research.3b.grk][9] | Audited read of the ten ranked ready task beads before writing the impact report | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.8.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.3.1.1/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-g1.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gn.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.1.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
