# Bead: bob-cli-1ab — Mac Capture RefsReparentFetchingTests capability probe sometimes answers unknown under load

[Bead Pages](../README.md) / bob-cli-1ab

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 10:45:47 EST

## Description

Proposed by `bob-cli-19n.1.8` (note 2), triaged by the `bob-cli-19n.1` land agent.

In bob-mac-capture this test failed once in the full portable suite on athena: the first capability probe answered `unknown` instead of `supported`. It then passed 5 of 5 times alone on the same tree. The epic did not touch the Refs code.

The test asks a fake bob for its catalog through a real process, so a slow start under load is the likely cause, but that is not proven. `Tests/RefsCoreTests/RefsReparentFetchingTests.swift`, line 167.

---

\## Flake report

- **Test:** `RefsCoreTests::RefsReparentFetchingTests.testCapabilityProbesTheCatalogOnceAndRemembersSupport`
- **Repro:** `just portable-check`

1 failure in one full portable run on athena, then 5 passes in 5 runs alone on the same tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ab: Mac Capture RefsReparentFetchingTests capability probe sometimes answers unknown under load [open]"]
```
