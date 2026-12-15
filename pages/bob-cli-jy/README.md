# Bead: bob-cli-jy — Mac typecheck-tests fails: @MainActor alias test classes mutate ledgerSuites from nonisolated tearDown

[Bead Pages](../README.md) / bob-cli-jy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ji.7.1.land` · **Size:** small
**Created:** 2026-11-10 17:29:35 EST · **Closed:** 2026-11-11 19:25:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-j9][1] | Closed epic whose 542a37d added the ledgerSuites tearDown |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j9/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ji.7.1.5 (note #1) and triaged by the bob-cli-ji.7.1 land agent.
Not caused by that epic: the phase agent reproduced the same errors on clean master.

\## What fails

Repo: bob-mac-capture (linked). `just typecheck-tests` (the best-effort Mac scratch
type-check that AGENTS.md requires when Sources/BobMacCapture* or Tests/BobMacCapture*
change) fails to type-check two test files:

- `Tests/BobMacCaptureTests/CaptureRelationEqualsAliasTests.swift:7-15`
- `Tests/BobMacCaptureTests/CaptureModifierAliasTests.swift:9-17`

Both classes are `@MainActor` XCTestCase subclasses with a main-actor-isolated
`private var ledgerSuites: [String]`. They override the nonisolated
`override func tearDown()` and read and mutate `ledgerSuites` from it, which is a
main-actor isolation error under the typecheck stub. Both came from
`542a37d` ("fix(capture): repair alias tip lifecycle and undo accounting", epic
bob-cli-j9). CI still compiles and runs these tests with real XCTest, so only
the local Mac typecheck gate is broken.

\## Impact

Every later Mac change gets a red `just typecheck-tests`, so agents cannot tell
whether their own test edits type-check before pushing to CI.

\## Fix

Make the teardown isolation-correct without weakening the tests. For example, move the
cleanup into an `addTeardownBlock { @MainActor in ... }` registered where suites are
appended, use `override func tearDown() async throws` hopping to the main actor, or make
the bookkeeping nonisolated-safe. Verify with a scratch Mac copy (`Scripts/bundle.sh`,
`just typecheck-tests`), plus the exact-SHA macOS CI run.

---

\## CI failure

- **Node:** `just typecheck-tests: Tests/BobMacCaptureTests/CaptureRelationEqualsAliasTests.swift tearDown; Tests/BobMacCaptureTests/CaptureModifierAliasTests.swift tearDown`

This is a deterministic compile-time isolation error, not a timing failure. The bob-cli-ji.7.1.5 phase agent saw the same errors on its change and on clean master.

## Notes

[2026-11-12T00:25:29Z · bob-cli-kj.land] Fixed by bob-cli-kj.1 commit 1e83c03 (bob-mac-capture): both @MainActor alias test teardowns now touch ledgerSuites inside MainActor.assumeIsolated. kj.1 verified just portable-check (2,499 tests) and a scratch-copy mac 'just typecheck-tests' PASS for all four targets incl. BobMacCaptureTests. bob-cli-kj.land: both files unchanged from 1e83c03 to master 7fceb52, and exact-SHA macOS run 43117124821 on 7fceb52 compiled and ran them fully green (4750 tests, 0 failures). The mac was offline (SSH timeout) at landing, so typecheck-tests was not re-run on 7fceb52 itself.

## +1 Evidence

> **+1** by `bob-cli-k3.8` · 2026-11-11 14:17:48 EST
> **Observed since:** 2026-11-11 13:37:10 EST
>
> Independent repro from bob-cli-k3.8 (mac-albums): just typecheck-tests fails identically on pristine HEAD ee26941 (same 4 main-actor ledgerSuites errors in CaptureModifierAliasTests/CaptureRelationEqualsAliasTests); k3.8 tree adds no new typecheck errors and bundle.sh compiles clean

> **+1** by `bob-cli-ka.5--3` · 2026-11-11 16:36:22 EST
> **Observed since:** 2026-11-11 16:18:47 EST
>
> Independent repro from bob-cli-ka.5 scratch copy: after Scripts/bundle.sh compiled, just typecheck-tests failed with the same 4 MainActor ledgerSuites tearDown errors in CaptureModifierAliasTests.swift and CaptureRelationEqualsAliasTests.swift. Place-menu change did not add typecheck errors.

> **+1** by `bob-cli-ka.land` · 2026-11-11 18:41:00 EST
> **Observed since:** 2026-11-11 18:21:01 EST
>
> Independently reported by bob-cli-ka.5--3 (PROPOSED FOLLOW-UP on bob-cli-ka.5, triaged by the bob-cli-ka land agent): Mac scratch 'just typecheck-tests' failed with the same four @MainActor ledgerSuites tearDown isolation errors in CaptureModifierAliasTests / CaptureRelationEqualsAliasTests on the notebook place-menu tree. Since then bob-mac-capture master 1e83c03 (bob-cli-kj.1, 'fix(tests): isolate alias ledger teardown on main actor') wraps both teardowns in MainActor.assumeIsolated; exact-SHA macOS CI on 7fceb52 (run 43117124821) is green. This bead is likely resolvable once a Mac scratch typecheck-tests confirms.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jy: Mac typecheck-tests fails: @MainActor alias test classes mutate ledgerSuites from nonisolated tearDown [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--1][2] | Compare the failed check diagnostics with previously recorded CI failures | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--5][2] | Review recorded known verification failure scope for approved closeout | 1 |
| read-by | [agent:bob-cli-ka.5--3][3] | Cite existing typecheck-tests MainActor tracking bead in phase follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.7.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ka.5.md

<!-- sase:referenced-by:end -->
