# Bead: bob-cli-1ac — sase test\_admitted\_run\_executes\_its\_child\_once sometimes fails in a loaded full check

[Bead Pages](../README.md) / bob-cli-1ac

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 10:46:01 EST

## Description

Proposed by `bob-cli-19n.1.3` (note 3), triaged by the `bob-cli-19n.1` land agent.

In the sase repo this test failed once on apollo during a full `sase tool run check` (run `131135a92ab9c0d6f469fc6beabd8a84`, base `ca13106c9f`) and passed at once when run again on the same tree. The phase described it as an admission timing flake and did not touch that code.

---

\## Flake report

- **Test:** `tests/tool/test_admission.py::test_admitted_run_executes_its_child_once`
- **Repro:** `sase tool run check`

1 failure in one full parallel run on apollo, then 1 pass on an immediate rerun of the same tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ac: sase test_admitted_run_executes_its_child_once sometimes fails in a loaded full check [open]"]
```
