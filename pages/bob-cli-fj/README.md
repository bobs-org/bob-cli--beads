# Bead: bob-cli-fj — Mac CI Build: eventWarningBanner is missing a return after inline Markdown setup

[Bead Pages](../README.md) / bob-cli-fj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fc.land` · **Size:** small
**Created:** 2026-11-01 21:40:43 EST · **Closed:** 2026-11-05 19:56:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f6][1] | The Calendar landing commit introduced the missing return; f6 was closed before this audit. |
| related | [bead:bob-cli-fp][2] | Third macOS Build error (eventWarningBanner opaque return) in the same CI runs; both must land for Build to go green |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f6/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fp/README.md

<!-- sase:links:end -->

## Description

Observed while auditing bob-cli-fc.4. bob-mac-capture runs https://github.com/bobs-org/bob-mac-capture/actions/runs/41377358537 (6f13e48) and https://github.com/bobs-org/bob-mac-capture/actions/runs/41378013621 (1b196f4) both fail Build at Sources/BobMacCapture/CapturePanelView.swift:4688:18: function declares an opaque return type, but has no return statements. The bob-cli-f6 landing commit 6f13e48 added local displayHeadline setup to eventWarningBanner but left its final VStack without return or a result builder. fc.4 edits another method. Restore an explicit return or appropriate builder, compile the macOS targets, and verify the method; follow linked repo AGENTS.md. f6 is already closed, no active epic owns this defect; duplicate and recent-task sweeps found none.

---

\## CI failure

- **Node:** `macOS 26 SwiftPM / Build / CapturePanelView.eventWarningBanner`

Both clean-base run 41377358537 and later run 41378013621 fail on the identical Swift opaque-return compile error; source has statements before an unreturned VStack.

## Notes

[2026-11-02T12:04:18Z · bob-cli-fn.land] Resolution evidence (bob-cli-fn land audit): bob-mac-capture 2884ea2 'fix(build): restore the BobMacCapture build and test type-check' adds the missing eventWarningBanner return; master CI run 41435470545 on 2884ea2 passes the Build step. The Test step still fails on hosted XCTests tracked by bob-cli-f3 and bob-cli-fu.

[2026-11-06T00:56:17Z · bob-cli-h8.land] The Build step succeeds on bob-mac-capture master run 42123822997 on 3ba25d65 (2026-11-05), checked by the bob-cli-h8 land agent (Lint and Build ok), so eventWarningBanner compiles.

## +1 Evidence

> **+1** by `bob-cli-fn.land` · 2026-11-02 04:55:05 EST
> **Observed since:** 2026-11-02 04:44:07 EST
>
> Landing triage of bob-cli-fn.4 note #1: independently checked fn.4 SHA 0f2f46f macOS CI run 41422994551. Build still fails in eventWarningBanner at CapturePanelView.swift:4890 with the same opaque-return error, preventing the list AppKit tests from running. This is pre-existing, not caused by capture lists. Evidence: https://github.com/bobs-org/bob-mac-capture/actions/runs/41422994551
>
> **References:** file:explicit:40ebc33c0a7f0e88e5d9dbd3

## References

- file:explicit:40ebc33c0a7f0e88e5d9dbd3

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fj: Mac CI Build: eventWarningBanner is missing a return after inline Markdown setup [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-h8.land][1] | Verify mac bead closes | 3 |
| read-by | [agent:research.3b.mus][2] | research top beads needs final ranking details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
