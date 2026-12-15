# Bead: bob-cli-lp — relation-chips MN-click cursor/focus assertion flakes under full bob-plugins npm test load

[Bead Pages](../README.md) / bob-cli-lp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ln.land` · **Size:** small
**Created:** 2026-11-15 07:15:17 EST · **Closed:** 2026-11-27 10:08:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3w][1] | Same full-suite parallel-load timing flake family in bob-plugins npm test |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3w/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `scripts/test-ledger-tools-relation-chips.cjs::MN click opens the source at its occurrence line and column, with Mod-click using a new pane`
- **Repro:** `npm test (full bob-plugins suite); isolated: node --test scripts/test-ledger-tools-relation-chips.cjs`

Repo: bob-plugins (linked). Test: scripts/test-ledger-tools-relation-chips.cjs, "MN click opens the source at its occurrence line and column, with Mod-click using a new pane" (assertion near line 1131, cursor/focus call order).

Observations:
- bob-cli-ln.5 note #5 (2026-11-15): full `npm test` on unchanged bob-plugins 6615a3f failed relation-chips:1131 (MN-click cursor/focus timing) alongside the tracked 25 ms budget flakes; baseline collected before any edits in that phase.
- bob-cli-kb.2 note #1 (2026-11-11): "a transient Relation Chips click assertion failure that passed on clean HEAD" during a full run.
- bob-cli-ln.6 full `npm test` on 3a41a3e (2026-11-15) did not fail it.
- bob-cli-ln.land reran `node --test scripts/test-ledger-tools-relation-chips.cjs` three times serially on bob-plugins master 3a41a3e: 27/27 pass each time.

Fail rate: roughly 2 of the last ~4 recorded full-suite runs that mention it; 0/3 serial isolated runs. Parallel-only. The test awaits the async open then asserts setCursor/focus ordering; likely relies on a fixed microtask/timer turn that slips under suite load.

## Notes

[2026-11-27T15:08:18Z · 1h4] Triage 2026-11-27: bob-plugins f6167d4c (2026-11-25T23:09Z) replaced the 5 ms sleep with awaiting the focus promise (relation-chips.cjs:1131-1160); the last +1 (11-25T18:13Z) predates it.

## +1 Evidence

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:52:33 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land full bob-plugins npm test on master 9ae8142 (2026-11-17): relation-chips.cjs:1131 MN click deep-equal failed in the first full run; passed in isolation (2/2) and in a second full run.

> **+1** by `bob-cli-ms.8.3.1.land` · 2026-11-19 07:13:01 EST
> **Observed since:** 2026-11-19 07:06:02 EST
>
> Landing triage for bob-cli-ms.8.3.1.1 note 4 and bob-cli-ms.8.3.1.2 note 11: phase 1 full npm suite saw MN-click cursor/focus []; identical isolated relation-chip suites passed 27/27 on candidate and clean 281ee8a. Phase 2 run6 reproduced the same assertion on pristine 395088a under full npm test while candidate passed. Independent phase evidence matches this existing node; no duplicate task or product waiver.
>
> **References:** file:explicit:ada6f67bcfefb9e4ca2f7bdb

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-21 08:09:23 EST
> **Observed since:** 2026-11-21 07:48:35 EST
>
> bob-cli-o6.4.1.land (2026-11-21): full bob-plugins npm test on 767a597 plus the o6.4.1 title-range/badge tree failed relation-chips.cjs:1131 MN click deep-equal (expected cursor 3,22 + focus, got []) in the second of two full runs (8024/8030 pass, alongside the 25 ms event-link budget flake); first full run did not hit it; isolated node scripts/test-ledger-tools-relation-chips.cjs passed 27/27 three times serially. The diff touches no relation-chip code.

> **+1** by `bob-cli-ph.7.1.land` · 2026-11-25 13:13:16 EST
> **Observed since:** 2026-11-25 13:06:31 EST
>
> Triaged proposing bead bob-cli-ph.7.1.4 note #5: full npm test MN-click expected cursor/focus calls but got []. Independent unchanged 8254caa4 control: event-link-times, frees-marks and relation-chips suites pass 68/68 together, including the MN-click assertion. Same existing full-suite timing flake; no new task.

## References

- file:explicit:ada6f67bcfefb9e4ca2f7bdb

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-lp: relation-chips MN-click cursor/focus assertion flakes under full bob-plugins npm test load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ln.land][1] | Check whether the link and ready status landed before the timeout | 1 |
| read-by | [agent:bob-cli-mr.1][2] | checking if timing flake covers off-clock-link-chips | 1 |
| read-by | [agent:bob-cli-n5.5][3] | Check if keep-moving live-preview timing flake is already tracked | 1 |
| read-by | [agent:bob-cli-n5.land][4] | Triage n5.5 PROPOSED FOLLOW-UP wall-clock perf misses against this task | 1 |
| read-by | [agent:bob-cli-o6.4.1.land][5] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-on.11.1.7.2--2][6] | Check whether its event-link mention covers the same timing assertion | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ln.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-o6.4.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.11.1.7.2.md

<!-- sase:referenced-by:end -->
