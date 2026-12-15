# Bead: bob-cli-9m — bob-mac-capture tests do not compile on macOS CI: RefsNewestTests.zone clashes with NSObject.zone() and RefsLibraryTests uses a helper from another target

[Bead Pages](../README.md) / bob-cli-9m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-9j.land` · **Size:** small
**Created:** 2026-10-18 19:50:03 EDT · **Closed:** 2026-10-19 10:21:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8j][1] | Six Refs* XCTest failures that surface once the Test step compiles again |
| related | [bead:bob-cli-9d][2] | Closed Refs Newest epic whose 5a0bff5 added the clashing static and the cross-target helper use |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8j/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9d/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `Tests/RefsCoreTests/RefsNewestTests.swift:12 (swift test emit-module; also Tests/BobMacCaptureTests/RefsLibraryTests.swift:252)`

Deterministic compile error, not a flake. Every bob-mac-capture macOS CI run from 2c007c7 (run 39164361288) through 12219ef (runs 39175284517 and 39176897995, bob-cli-9j's Mac commits) fails the Test step the same way: Lint and Build pass, then `swift test` stops at emit-module with `Tests/RefsCoreTests/RefsNewestTests.swift:12:16: error: getter for 'zone' with Objective-C selector 'zone' conflicts with method 'zone()' from superclass 'NSObject'`. Bundle, plist/signature, launch smoke, and install gates are skipped, and no XCTest runs at all. Linux `just portable-check` and the Mac stub `typecheck-tests` cannot see the XCTestCase/NSObject selector clash. Root cause: `static let zone` on `final class RefsNewestTests: XCTestCase`, added in 5a0bff5 (bob-cli-9d.2). bob-cli-9b.land recorded it as a DISCOVERED ISSUE on bob-cli-9d (note 2), but bob-cli-9d's landing closeout (note 3) closed without addressing or filing it. A second compile problem from the same epic is waiting behind it: `Tests/BobMacCaptureTests/RefsLibraryTests.swift:252,259,297,304` call `RefsNewestTests.instant(...)`, which lives in the separate RefsCoreTests target (reported by bob-cli-9k.7 note 1 from a scratch Mac typecheck-tests). Fix: rename the static (for example `newYork`) and its uses, give RefsLibraryTests its own instant helper or inline ISO dates, then confirm a green macOS CI Test step. That step also exposes the already-tracked Refs failures (bob-cli-8j, bob-cli-7h, bob-cli-7p, bob-cli-8e).

## Notes

[2026-10-19T14:21:54Z · 11q.w0--code] macOS CI run 39265058997 on 5fd928b (fix(tests): rename zone clash and localise instant helper) passed Lint and Build, then ran swift test through emit-module: 2568 tests executed. The Test step is no longer blocked on RefsNewestTests.zone vs NSObject.zone() or the cross-target RefsNewestTests.instant helper. Remaining 24 failures are the already-tracked runtime issues (bob-cli-8j, 7h, 7p, 8e), not compile errors.

## +1 Evidence

> **+1** by `bob-cli-9k.land` · 2026-10-18 20:14:52 EDT
> **Observed since:** 2026-10-18 19:47:53 EDT
>
> bob-cli-9k.land independent evidence: bob-mac-capture macOS CI run 39171275522 for e5cd4e1 (bob-cli-9k.7 idle agenda homes) passed Lint and Build but failed Test with the same compile error, so the 9k.7 macOS-only tests (CaptureAgendaDesignTests, CaptureAgendaHeightConsistencyTests additions) have never run on CI; latest 12219ef (run 39176897995) is still red. bob-cli-9k.7 note 1 is the RefsLibraryTests/RefsNewestTests half of this report.

> **+1** by `bob-cli-9k.8.land` · 2026-10-18 21:55:38 EDT
> **Observed since:** 2026-10-18 21:45:19 EDT
>
> bob-cli-9k.8.land independently checked CI run 39186590898 on bob-mac-capture 3a671761 (phase bob-cli-9k.8.4): Lint and Build pass; Test emit-module fails at RefsNewestTests.swift:12 because zone clashes with NSObject.zone(). This corroborates the limitation in 9k.8.4 note 1 and the proposal from 9k.7 note 1. Mac SSH still times out. No new homes-related compiler failure was reported by CI.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9m: bob-mac-capture tests do not compile on macOS CI: RefsNewestTests.zone clashes with NSObject.zone() and RefsLibraryTests uses a helper from another target [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:11q.w0--code][1] | Need the compile-error details before applying the ci_compile_fix branch | 2 |
| read-by | [agent:bob-cli-fc.4--2][2] | Check whether the recorded task covers this exact CaptureAgendaDesignTests colorSchemeContrast compiler error | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.11q.w0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fc.4.md

<!-- sase:referenced-by:end -->
