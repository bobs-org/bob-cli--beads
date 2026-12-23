# Bead: bob-cli-14q — install\_ui ETA test fails when CARGO\_TARGET\_DIR holds a local-install build

[Bead Pages](../README.md) / bob-cli-14q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 10:04:20 EST

## Description

\## Bug

- **Location:** `scripts/lib/install_ui/tests/test_install_all.py, EarnedEtaTests.test_seeded_history_shows_bar_range_plan_and_summary`

    mkdir -p /tmp/ctd/local-install
    CARGO_TARGET_DIR=/tmp/ctd python3 -B -m unittest discover -s scripts/lib/install_ui/tests -t scripts/lib -k test_seeded_history_shows_bar_range

It fails with "'usually' not found" and shows "first timed build on athena". With an empty /tmp/ctd, or the variable unset, it passes.

Root cause: the install_ui test sandbox copies the caller's environment, and `history._build_dir` reads CARGO_TARGET_DIR. When that folder holds a `local-install` build, `predict_kind` answers "rebuild" instead of "cold", and the test seeded history only for cold builds. Fix: drop CARGO_TARGET_DIR from `Sandbox.base_env` in scripts/lib/install_ui/tests/test_install_all.py, or point it inside the sandbox as test_live.py does.


just check-scripts stops at this suite and skips the ones after it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14q: install_ui ETA test fails when CARGO_TARGET_DIR holds a local-install build [open]"]
```
