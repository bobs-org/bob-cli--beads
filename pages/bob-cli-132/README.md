# Bead: bob-cli-132 — sase-bob test\_macro\_workflow reads the developer's own sase.yml, so 6 tests fail when enforcement is on

[Bead Pages](../README.md) / bob-cli-132

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ke--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ke.md) · **Size:** small
**Created:** 2026-12-22 11:09:01 EST

## Description

In `sase-bob` at 2f87891, six of the twelve tests in `tests/test_macro_workflow.py`
fail on any machine whose own `~/.config/sase/sase.yml` sets
`bob_sase.enforcement.enabled: true`, as Bryan's shared chezmoi config does. CI has no
such file, so CI passes them and only local runs of `sase tool run check` go red.

Root cause: the `#bob` macro's Python steps run in a child interpreter that calls
`load_config()` for real. The autouse `_isolate` fixture in `tests/conftest.py`
redirects `SASE_HOME` and `BOB_DIR` but not `HOME` or `XDG_CONFIG_HOME`, and the
`use_config` monkeypatch cannot reach a child process. With enforcement on, the bind
step takes the claim path and journals `agent_not_live` where the tests expect
`bob_missing` or a plain bind.

Evidence, same tree and venv (source sase c29ddd01db), changing only `HOME`:

- empty `sase.yml`: 12 passed
- `bob_sase: {dispatch: {enabled: true}}`: 12 passed
- `bob_sase: {enforcement: {enabled: true}}`: 6 failed, 6 passed

Fix: point the config home at a temporary directory for these tests (or in `_isolate`),
then confirm all 12 pass on a machine with enforcement on. Reproduce in a source-backed
venv (see bob-cli-11m).

---

\## CI failure

- **Node:** `tests/test_macro_workflow.py::test_a_missing_bob_never_blocks_the_launch (+5, sase-bob repo)`

Fails on every run with bob_sase.enforcement.enabled true in the user's sase.yml and passes on every run without it; only HOME differs.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-132: sase-bob test_macro_workflow reads the developer's own sase.yml, so 6 tests fail when enforcement is on [open]"]
```
