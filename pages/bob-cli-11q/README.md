# Bead: bob-cli-11q — sase-bob CI: test\_apply\_switch\_is\_idempotent\_and\_replays\_launch\_and\_drop\_refuse gets a failed gate-command record

[Bead Pages](../README.md) / bob-cli-11q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** large
**Created:** 2026-12-20 15:24:31 EST

## Description

Found by the bob-cli-11d land agent while separating epic-caused sase-bob CI failures from older ones.

sase-bob CI on main fails `tests/test_handoff.py::test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse`. The asserted gate-command JSON line comes back `{'detail': ..., 'status': 'failed'}` instead of the expected `'status': ...'nothing changed'` record. It already failed in pre-epic run 50647964054 (94d0d9a) and still fails in run 50668207839 (15ad1bf). It passed in the lander's local source-backed venv (source sase 76a9dce932 + source sase-core 8263c2a2 + sase-research-artifacts). Find what differs in CI, such as the sase master checkout, missing research provider, PATH, or home layout, and make the test hermetic.

---

\## CI failure

- **Node:** `tests/test_handoff.py::test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse (sase-bob repo)`

Fails identically in sase-bob CI runs 50647964054 (94d0d9a, pre-epic) and 50668207839 (15ad1bf); passes locally, so it is environment-dependent rather than random

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11q: sase-bob CI: test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse gets a failed gate-command record [open]"]
```
