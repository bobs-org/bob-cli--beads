# Bead: bob-cli-13i — SASE hijack roster test fails under coverage on Python 3.14 because the filesystem guard catches coverage itself

[Bead Pages](../README.md) / bob-cli-13i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) · **Size:** small
**Created:** 2026-12-22 14:11:42 EST

## Description

Proposed by bob-cli-125.1.5 (note 2). Reproduced by the bob-cli-125.1 land agent on SASE 76402da3e1 with Python 3.14.7 and coverage 7.18.0.

In the SASE repo, `test_scheduled_decision_canonicalizes_paths_on_the_hijack_worker` passes normally and fails every time with `--cov`.

Root cause: on Python 3.14 coverage uses its `sys.monitoring` core. On the first branch event in a file it reads that file's source on the current thread (`coverage/sysmon.py` compute_multiline_map, then `coverage/python.py` get_python_source). Here that is `pump_tasks.py`, inside the block the main-thread filesystem guard protects, so the guard reports coverage's own `os.stat`.

Hosted Full CI is not affected today: it measures coverage on 3.12, and all four 3.12 shards passed in run 51102059476. Local coverage runs on 3.14 are.

Fix: let `tests/_main_thread_fs_guard.py` ignore calls whose stack comes from the coverage package. Keep the guard strict for SASE's own code.

---

\## Bug

- **Location:** `sase tests/_main_thread_fs_guard.py; tests/ace/tui/test_agent_hijack_roster_offload.py::test_scheduled_decision_canonicalizes_paths_on_the_hijack_worker`

In the SASE repo with Python 3.14: .venv/bin/python -m pytest tests/ace/tui/test_agent_hijack_roster_offload.py -n0 --cov=src/sase. It raises MainThreadFsViolation; without --cov it passes.

Local coverage runs on 3.14 fail. Hosted Full CI measures coverage on 3.12 and passes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13i: SASE hijack roster test fails under coverage on Python 3.14 because the filesystem guard catches coverage itself [open]"]
```
