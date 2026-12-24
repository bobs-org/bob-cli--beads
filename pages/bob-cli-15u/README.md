# Bead: bob-cli-15u — Mac Refs panel rejects bob plan schema 3, so its Today marks go stale

[Bead Pages](../README.md) / bob-cli-15u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-15t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-15t.plan/README.md) · **Size:** small
**Created:** 2026-12-24 11:04:50 EST

## Description

Bob Mac Capture's Refs panel reads Today from `bob plan -f json` and requires
`schema_version` 2. bob has returned schema 3 since bob-cli `3de72bfd8` (2026-11-01,
`feat(plan)!: retire the daily type cap and plan.strict`). The decode fails on every
refresh, and `runTodayPass` in `Sources/BobMacCapture/Refs/RefsLibrary.swift` swallows the
error and keeps the last Today value. The panel's Today marks can therefore be stale or
missing.

**Likely fix:** accept schema 3 (and 2, if older bob must still work) in
`BobRefsFetcher.plan()`. The panel needs only `today_tasks`, which schema 3 still sends with
the same keys. Update the mismatch tests to use a schema that is really unsupported, and
correct `docs/refs.md` and `docs/protocol.md`, which still say schema 2.

**How it was found:** by reading code while planning the REVIEW lane (`bob-cli-15t`), plus a
live `bob plan -f json` that returned `schema_version` 3. The Mac app itself was not run.

---

\## Bug

- **Location:** `bob-mac-capture Sources/RefsCore/RefsFetching.swift BobRefsFetcher.plan(); Sources/BobMacCapture/Refs/RefsLibrary.swift runTodayPass`

1. Run `bob plan -f json` and note `"schema_version": 3`.
2. Read `BobRefsFetcher.plan()`: it decodes with `expectedSchema: 2`.
3. `testSchemaMismatchSurfaces` in `Tests/RefsCoreTests/RefsFetchingTests.swift` already asserts that schema 3 throws `schemaMismatch(expected: 2, actual: 3)`.


The Refs panel's Today marks stay on the last good value, or are missing, and nothing tells Bryan why.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15u: Mac Refs panel rejects bob plan schema 3, so its Today marks go stale [open]"]
```
