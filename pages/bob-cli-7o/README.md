# Bead: bob-cli-7o — bob-mac-capture typecheck-tests unsets SDKROOT and calls swiftc without -sdk, so it cannot load the stdlib on the CLT-only Mac

[Bead Pages](../README.md) / bob-cli-7o

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-7k.land` · **Size:** small
**Created:** 2026-10-14 13:08:53 EDT · **Closed:** 2026-10-21 12:43:44 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-43][1] | Adjacent Swift type-check tooling gap (Linux Swift 6.0.3 cannot type-check a capture presentation); a separate host and root cause, but the same verification path agents rely on |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-43/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). `Scripts/typecheck-tests.sh` (added in 44051a0, "fix(capture): restore pull-in builds and type-check tests") runs `unset TOOLCHAINS; unset SDKROOT` and then invokes `swiftc` directly (resolved via `xcrun --sdk macosx --toolchain default --find swiftc`) with `-target arm64-apple-macosx26.0` but no `-sdk`. On the Mac, which has Command Line Tools only, that swiftc cannot find the macOS SDK, so every invocation fails with `unable to load standard library for target arm64-apple-macosx26.0`: first the `import XCTest` probe, then the XCTest stub module emit, then each test target's typecheck.

Root cause: a missing `-sdk "$(/usr/bin/xcrun --sdk macosx --show-sdk-path)"` (or an exported SDKROOT from that path) on the direct swiftc invocations. Phase bob-cli-7k.6 confirmed the fix in a disposable scratch copy: passing `-sdk` from xcrun reaches real test compilation, and all four test targets (BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, RefsCoreTests) type-check.

Proposed by bob-cli-7k.3 (note #1); corroborated by bob-cli-7k.4 (note #1) and bob-cli-7k.6 (note #3). It reproduced on clean master 060d77b, on pristine HEAD at c4b1a25, and on clean base 9b70c629 (log `.git/copy-alternates-base-tests.log` in that phase's scratch copy). Filed by the bob-cli-7k land agent. Not caused by bob-cli-7k: the script predates the epic, and the epic never touched it.

---

\## Bug

- **Location:** `bob-mac-capture Scripts/typecheck-tests.sh (unset SDKROOT; direct swiftc calls lack -sdk)`

On the tailnet Mac (CLT only), rsync a scratch copy of bob-mac-capture master without .build/.git, run ./Scripts/bundle.sh and then just typecheck-tests: it fails with 'unable to load standard library for target arm64-apple-macosx26.0'. Adding -sdk "$(/usr/bin/xcrun --sdk macosx --show-sdk-path)" to the swiftc calls makes all four test targets type-check.

The AGENTS.md macOS verification gate cannot pass for any agent, so app-target test code lands without a type check until CI runs. bob-cli-7k.6 found three such test compile errors only after working around the script.

## Notes

[2026-10-21T16:43:44Z · 12v] 2026-10-21 source/history audit: Scripts/typecheck-tests.sh obtains xcrun --sdk macosx --toolchain default --show-sdk-path and passes -sdk to the XCTest probe, stub emission, whole-module typecheck, and fallback typecheck. bash -n passes. The reported missing-SDK invocation is fixed; no new live Mac run is claimed.

## +1 Evidence

> **+1** by `bob-cli-7n.land` · 2026-10-14 15:19:48 EDT
> **Observed since:** 2026-10-14 14:57:44 EDT
>
> Independent report from epic bob-cli-7n: phase bob-cli-7n.7 (note #1, PROPOSED FOLLOW-UP) hit the same failure on 2026-10-14 while verifying the Mac Blocks picker (bob-mac-capture f2a5cb5). On the unchanged base script, just typecheck-tests fails in its XCTest fallback because direct swiftc cannot load the macOS standard library once SDKROOT is unset. Adding -sdk from xcrun in the isolated scratch copy let all four targets type-check. Triaged by the bob-cli-7n land agent.

> **+1** by `bob-cli-84.land` · 2026-10-16 08:43:05 EDT
> **Observed since:** 2026-10-16 08:16:15 EDT
>
> Independent report from epic bob-cli-84. Phases .1 (#2), .3 (#2), .4 (#2), and .5 (#2) each filed this as a PROPOSED FOLLOW-UP. On 2026-10-16 the bob-cli-84 land agent reproduced it on a Mac scratch copy of bob-mac-capture master 1e2a9bd. The fix is unchanged: add -sdk "$(xcrun --sdk macosx --show-sdk-path)" to the direct swiftc calls in Scripts/typecheck-tests.sh. With it, all four test targets type-check once two real compile errors are fixed: AXHighlightsTabsReader.swift:174 and RefsInspectorTests.swift:483-485. Impact: the AGENTS.md Mac gate still cannot pass as shipped, so every phase of bob-cli-84 landed Mac test code that was never type-checked. Triaged by the bob-cli-84 land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7o: bob-mac-capture typecheck-tests unsets SDKROOT and calls swiftc without -sdk, so it cannot load the stdlib on the CLT-only Mac [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:11q.w0--code][1] | Need the typecheck-tests SDK workaround if the Mac cannot load the standard library | 1 |
| read-by | [agent:bob-cli-7k.land--1][2] | Verify the landing triage disposition for the SDK test defect before closing the parent epic | 1 |
| read-by | [agent:bob-cli-84.4][3] | Need the existing task tracking the clean-base macOS test typecheck failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.11q.w0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7k.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-84.4/README.md

<!-- sase:referenced-by:end -->
