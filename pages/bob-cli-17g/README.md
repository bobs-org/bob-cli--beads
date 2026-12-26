# Bead: bob-cli-17g — sase test\_files\_dispatch\_skips\_active\_and\_workspace\_fallback depends on test order

[Bead Pages](../README.md) / bob-cli-17g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 04:47:08 EST

## Description

Proposed by `bob-cli-16u.1.4` (note 2) and triaged by the bob-cli-16u.1 land agent. This is in the sase repository.

Root cause: `tests/ace/tui/widgets/test_agent_deltas_live.py` leaves two linked repos in the module-level `_selected_agent_linked_delta_cache` (`src/sase/ace/tui/widgets/file_panel/_linked_deltas.py`) for the default test agent. When it runs first in the same worker, the Files deck of `test_files_dispatch_skips_active_and_workspace_fallback` reports 2 pages instead of none.

Fix: reset that cache between tests, for example in an autouse fixture. Clearing it first makes the test pass.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback`
- **Repro:** `pytest -n0 tests/ace/tui/widgets/test_agent_deltas_live.py tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback`

Fails every time in this order on clean sase 87312d3816, and passes alone or after the cache is cleared.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17g: sase test_files_dispatch_skips_active_and_workspace_fallback depends on test order [open]"]
```
