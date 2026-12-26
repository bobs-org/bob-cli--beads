# Bead: bob-cli-17h — sase real-timer index drift test misses its 3 s limit under load

[Bead Pages](../README.md) / bob-cli-17h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** large
**Created:** 2026-12-26 04:47:22 EST

## Description

Proposed by `bob-cli-16u.1.3` (note 1) and triaged by the bob-cli-16u.1 land agent. This is in the sase repository.

The test waits for a real timer to route an index-only change and gives it 3 seconds. At load average 26 it once got nothing in that time (`queries=[], applied=[]`). The phase under test did not touch this code.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agents_delta_latency.py::test_mounted_real_timer_routes_index_only_drift_to_delta`
- **Repro:** ``

Failed once in a full scoped run at load average 26. Alone it passed 3 of 3 with the phase's change and 2 of 2 on clean sase 87312d3816.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17h: sase real-timer index drift test misses its 3 s limit under load [open]"]
```
