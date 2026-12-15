# Bead: bob-cli-ae — RefsListScrollHostedTests.testHostedGrownContentAboveTopStillShowsTop marks the old first row as newly first

[Bead Pages](../README.md) / bob-cli-ae

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-a8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a8.land.md) · **Size:** small
**Created:** 2026-10-20 19:06:05 EDT · **Closed:** 2026-10-23 17:18:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7h][1] | Different list versus inspector hosted-scroll failures in the same Mac CI suite |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7h/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture. Proposing bead: bob-cli-a8 landing audit. CI assertion at line 59 says Optional(ref/papers/hosted_0.md) equals itself when the test expects a different first row. Exact root cause is in installScannedFixture: it marks listing.orderedIDs.prefix(3) as scanned, so the old first row remains first, contradicting the test's premise that new content was inserted above it. Correct the fixture to promote later rows into Just scanned, retaining assertions for top offset, changed first row, and selected first row. Reproduces in macOS CI runs 39499997621 at pre-epic 785508c, 39505351980, and 39511067813. Distinct from bob-cli-7h's inspector notes paging failures; this is the Refs list fixture. No causal active epic. Small because the fixture contradiction and narrow correction are verified in source.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsListScrollHostedTests.swift::testHostedGrownContentAboveTopStillShowsTop`

Identical failure on three consecutive observed states: pre-epic 785508c (run 39499997621), e99cec6 (39505351980), and 1d5735a (39511067813). No passing rerun observed.

## Notes

[2026-10-23T21:18:15Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-mac-capture 8674946 (installScannedFixture takes suffix(3)). testHostedGrownContentAboveTopStillShowsTop passes in Mac CI 39998376587, 40011724496, and the latest 40022625780.

## References

- file:explicit:78b480232df324bc6ff25313

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ae: RefsListScrollHostedTests.testHostedGrownContentAboveTopStillShowsTop marks the old first row as newly first [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
