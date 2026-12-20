# Bead: bob-cli-11k — SASE AXE test\_run\_configured\_chop\_once\_records\_unresolved\_secret\_as\_check\_error reports skipped under 14-worker load

[Bead Pages](../README.md) / bob-cli-11k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** large
**Created:** 2026-12-20 15:18:08 EST

## Description

Proposed by bob-cli-11d.3 (note #5, PROPOSED FOLLOW-UP) and triaged by the bob-cli-11d land agent.

In the sase repo, the full `sase tool run check` run 7a03342851f7fb0e9fd426a6a78bfc90 (14 workers) failed `test_run_configured_chop_once_records_unresolved_secret_as_check_error`: the outcome was `skipped` where `check_error` was expected. The same test passed on clean 31a0164cc4, and all 19 tests in `test_axe_chop_runner_script.py` passed on the unchanged phase tree, so it is load- or order-dependent. Find the shared state or timing that turns an unresolved secret into a skip under parallel load.

---

\## Flake report

- **Test:** `tests/test_axe_chop_runner_script.py::test_run_configured_chop_once_records_unresolved_secret_as_check_error (sase repo)`
- **Repro:** ``

Failed (skipped vs check_error) in sase tool run check 7a03342851f7fb0e9fd426a6a78bfc90 with 14 workers; passed on clean 31a0164cc4 and in an isolated 19-test module run on the same unchanged tree

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11k: SASE AXE test_run_configured_chop_once_records_unresolved_secret_as_check_error reports skipped under 14-worker load [open]"]
```
