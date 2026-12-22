# Bead: bob-cli-127 — sase-bob research and capture e2e cannot run: they import sase.bead.work\_research, which SASE removed

[Bead Pages](../README.md) / bob-cli-127

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pl--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1pl.md) · **Size:** medium
**Created:** 2026-12-21 20:24:23 EST

## Description

Found while landing bob-cli-123 (a517c05). `tests/e2e/real_sase_research.py`
(`_exercise_work_research`) imports `sase.bead.work_research._research_clan_slug`. SASE
deleted that module in c36f70375d (`feat(bead)!: remove legacy research prompt rewriter,
keep declared swarm dispatch`), so every case that reaches it dies with
`ModuleNotFoundError`: all 10 cases in `tests/e2e/test_real_sase_research.py` and all 3
in `tests/e2e/test_real_sase_capture.py`. The research delivery path therefore has no
real-SASE e2e coverage right now. CI does not run the e2e lane, so nothing flags it.

Fix: port the helper to the declared swarm dispatch that replaced the rewriter, then run
both files with the setup in `tests/e2e/README.md`.

---

\## CI failure

- **Node:** `tests/e2e/test_real_sase_research.py::test_research_delivery_approved_and_gate_default_and_linker (+12, sase-bob repo)`

The imported module no longer exists in SASE master, so every run raises ModuleNotFoundError.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-127: sase-bob research and capture e2e cannot run: they import sase.bead.work_research, which SASE removed [open]"]
```
