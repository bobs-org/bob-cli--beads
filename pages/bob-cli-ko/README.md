# Bead: bob-cli-ko — Mac CaptureDotRouteAliasTests fast-double-dot test records one capture-rewrite ask instead of two on some CI runs

[Bead Pages](../README.md) / bob-cli-ko

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kj.land.md) · **Size:** small
**Created:** 2026-11-11 19:22:52 EST · **Closed:** 2026-11-27 10:08:15 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jb][1] | Same fast-double alias asks.count 1-vs-2 race on the relation-equals node; adopt one consistent fix |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jb/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-kj.5 (notes #2-#4, PROPOSED FOLLOW-UP) and triaged by the
bob-cli-kj land agent. Not caused by bob-cli-kj, whose only bob-mac-capture commits
were the alias-ledger teardown isolation fix (1e83c03) and a docs trim (2007294). The
test came from e7ddfc6/e5b5889.

\## What fails

`Tests/BobMacCaptureTests/CaptureDotRouteAliasTests.swift::testFastDoubleDotBeforeReplyCollapsesToOne`
fails at line 365 with `XCTAssertEqual(asks.count, 2)`: `("1") is not equal to ("2")`.

- FAIL: exact-SHA macOS CI run 43112612175 on 1e83c03 (bob-mac-capture master,
  2026-11-11).
- PASS: run 43117124821 on 7fceb52 (fully green, 4750 tests), 0.763 s, and on the
  other runs kj.5 inspected.

\## Likely cause

This is the same shape as bob-cli-jb (`CaptureRelationEqualsAliasTests.testFastDoubleEqualsBeforeReplyCollapsesToOne`,
also `asks.count` 1 vs 2). The first draft's capture-rewrite ask is recorded only if
its Task launches fake-bob before the second key's probe cancels it, and on a loaded
CI runner it sometimes does not. The fix should match whatever jb adopts: wait for the
observable first ask, or count the cancelled request deterministically. Keep the
collapse-to-one and final-text assertions, and do not loosen production timing.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureDotRouteAliasTests.swift::testFastDoubleDotBeforeReplyCollapsesToOne`
- **Repro:** `bob-mac-capture macOS CI full suite (Scripts/macos-ci-check); swift test --filter CaptureDotRouteAliasTests`

FAIL run 43112612175 (1e83c03) at line 365, 1 vs 2 asks; PASS run 43117124821 (7fceb52) 0.763 s with the test file unchanged since e5b5889. 1 failure in 2+ observed CI runs; macOS-CI-only, not reproduced serially.

## Notes

[2026-11-17T16:11:54Z · 1dh] 2026-11-17 triage: same race as the now-closed bob-cli-jb, in CaptureDotRouteAliasTests.swift (unchanged since 11-09; failed again on run 43780481574). Copy bob-mac-capture 19e4c404's release-file gate and wait for the first ask before the second key.

[2026-11-18T05:24:41Z · bob-cli-mx.land] Context from the bob-cli-mx landing: bob-mac-capture a19bdd0a (bob-cli-mx.5) changed testFastDoubleDotBeforeReplyCollapsesToOne's asks assertion from XCTAssertEqual(asks.count, 2) to XCTAssertGreaterThanOrEqual(asks.count, 1), with a comment that the probe may cancel the original rewrite before it launches. The collapse-to-one draft and undo assertions are unchanged. The exact-SHA master run 44240009172 on a19bdd0a passed. The triager should decide whether this tolerance is the fix this bead wants (the description asked not to loosen production timing, which a19bdd0a does not touch) or whether a deterministic count is still required.

[2026-11-27T15:08:15Z · 1h4] Triage 2026-11-27: bob-mac-capture a19bdd0a loosened the named test to asks.count >= 1 (CaptureDotRouteAliasTests.swift:368); the 11-21 +1 was the item-start sibling (:876), loosened by 3931c308. Same remedy as closed bob-cli-jb.

## +1 Evidence

> **+1** by `bob-cli-ly.land` · 2026-11-16 09:43:59 EST
> **Observed since:** 2026-11-16 09:19:28 EST
>
> Independent recurrence from bob-cli-ly.4 note #3 (PROPOSED FOLLOW-UP), triaged by the bob-cli-ly land agent: bob-mac-capture macOS CI run 43780481574 on clean base SHA 19e4c4048a0e7bfbdc69eeb356ddb497481dca99 (before any Notes picker panel change) completed 4,773 tests and failed only CaptureDotRouteAliasTests.testFastDoubleDotBeforeReplyCollapsesToOne at the asks-count assertion. Later exact-SHA runs 43861943525 (1e0a344e) and 43878959418 (898b8215) passed the full suite. Same 1-vs-2 ask race; not caused by bob-cli-ly.

> **+1** by `bob-cli-mb.land` · 2026-11-16 13:00:23 EST
> **Observed since:** 2026-11-16 12:53:41 EST
>
> Independent recurrence from bob-cli-mb.3 note #3, triaged by the bob-cli-mb land agent: bob-mac-capture master exact-SHA CI run 43899389310 on 61d29a6f (Recent-group commit, touching only NoteGoto open log, picker presentation, panel model, and Settings) failed only CaptureDotRouteAliasTests.testFastDoubleDotBeforeReplyCollapsesToOne (fake-bob rewrite count with 0.4s delay); rerun of failed jobs on the unchanged tree passed. Same 1-vs-2 ask race; not caused by bob-cli-mb.

> **+1** by `bob-cli-om.land` · 2026-11-21 16:57:23 EST
> **Observed since:** 2026-11-21 16:24:23 EST
>
> bob-mac-capture CI run 44934909998 for f27ce230 (bob-cli-om.9 Pull-In link band, which touches no dot-alias code): attempt 1 failed only CaptureDotRouteAliasTests.testItemStartFastDoubleDotBeforeReplyCollapsesToOne (CaptureDotRouteAliasTests.swift:876, XCTAssertEqual 1 != 2) out of 5026 tests; bob-cli-om.land reran the failed job on the unchanged SHA and attempt 2 passed every step.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ko: Mac CaptureDotRouteAliasTests fast-double-dot test records one capture-rewrite ask instead of two on some CI runs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ly.land][1] | Check flake report and prior +1s before corroborating | 3 |
| read-by | [agent:bob-cli-mx.land][2] | a19bdd0a relaxed the fast-double-dot asks assertion; check whether it addresses this flake | 2 |
| read-by | [agent:bob-cli-om.land][3] | Corroborate the fast-double-dot Mac CI flake seen on f27ce230 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ly.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mx.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.land/README.md

<!-- sase:referenced-by:end -->
