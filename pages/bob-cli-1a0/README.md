# Bead: bob-cli-1a0 — Mac Capture's record fixture test looks in the wrong folder on Linux with Swift 6.4

[Bead Pages](../README.md) / bob-cli-1a0

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 00:21:01 EST

## Description

Proposed by `bob-cli-19i.1.3` (note #1). The `bob-cli-19i.1` land agent confirmed the cause on apollo with Swift 6.4.0. The epic does not touch this test.

**Root cause.** `Tests/CaptureCoreTests/CaptureRecordTests.swift:149` finds the fixtures folder with `fixtureURL(".").deletingLastPathComponent()`. On Linux with Swift 6.4 that does not give `Tests/Fixtures`. A five-line script printed `/tmp/T/Fixtures/.` for the first step and `/tmp/T/Fixtures/..` for the second, which is the parent, `Tests/`. The test then finds 0 `record-parse-*.json` files and fails.

**Fix.** Build the folder URL directly instead of stepping up from `"."`, for example from a named fixture: `fixtureURL("record-parse-old-bob.json").deletingLastPathComponent()`. It is the only `fixtureURL(".")` call in the repository. Run `just portable-check` on Linux; macOS CI already passes.

---

\## CI failure

- **Node:** `CaptureCoreTests.CaptureRecordTests::testGeneratedRecordParseFixturesHaveDisjointSpans`

The path arithmetic is wrong on this toolchain every time. The phase saw it fail on untouched base code, and a separate script reproduced the wrong path. The land agent did not rerun the test itself.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a0: Mac Capture's record fixture test looks in the wrong folder on Linux with Swift 6.4 [open]"]
```
