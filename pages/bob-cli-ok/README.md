# Bead: bob-cli-ok — macos-ci-check GateTests exhaust tiny wall-clock deadlines under suite load

[Bead Pages](../README.md) / bob-cli-ok

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-oe.8.land` · **Size:** small
**Created:** 2026-11-21 08:33:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-th][1] | Same script's test suite (macos-ci-check GateTests deadlines); a fix here touches the same discovery code and tests |
| related | [bead:bob-cli-wf][2] | Shared gate test harness; timing flakes are distinct from cancellation classification |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-th/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wf/README.md

<!-- sase:links:end -->

## Description

In linked bob-mac-capture, Scripts/test_macos_ci_check.py runs mocked git/gh subprocesses with default discovery=2s, total=6s, command=3s (lines 478-480). GateTests.test_cancelled_run, test_colored_json_empty_then_matching_run, and test_completed_run_waits_for_lagging_job_status were reported by bob-cli-oe.8.4 note #1 to fail in full just check-scripts with deadline reached before starting an external command, then pass in isolation on clean bf590f32 in about 3s. Those files are unchanged by the jump-pin epic. Landing independently ran the whole Python module on 109c30db: 43 tests pass in 46.030s. Root cause scope: tiny real-time budgets in subprocess-based mocked tests are vulnerable to scheduler delay. Stabilize non-timeout scenarios using a deterministic clock or sufficient isolated test budgets while preserving explicit deadline/cancellation tests and production timeout behavior. One task covers these three cases because they share the harness cause. All-status filename/error searches, last-week task sweep, and all active epic scopes reviewed; no semantic duplicate or causal active epic.

---

\## Flake report

- **Test:** `Scripts/test_macos_ci_check.py::GateTests.test_cancelled_run`
- **Repro:** `just check-scripts; python3 -B Scripts/test_macos_ci_check.py`

Phase oe.8.4 note #1: three failures in one full check-scripts run, all three pass isolated on clean bf590f32; exact failure rate beyond this report unknown. Lander: full 43-test module passes unchanged at 109c30db in 46.030s; no fresh failure claimed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ok: macos-ci-check GateTests exhaust tiny wall-clock deadlines under suite load [ready]"]
```
