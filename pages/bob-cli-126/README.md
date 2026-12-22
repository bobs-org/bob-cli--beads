# Bead: bob-cli-126 — sase-bob main is red: 8 tests still expect hold reasons and ledger schema from before 9d6a293

[Bead Pages](../README.md) / bob-cli-126

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pl--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1pl.md) · **Size:** small
**Created:** 2026-12-21 20:24:15 EST

## Description

Found while landing bob-cli-123 (a517c05). In `sase-bob`, 9d6a293 changed runtime
constants without updating every test, so 8 tests fail deterministically on an
unmodified tree and on main's CI (run 50925095413):

- `tests/test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null`
  asserts ledger schema 11; `SCHEMA_VERSION` is now 12.
- `tests/test_reactions.py`: `test_redo_holds_when_the_live_recipe_drifts_after_reservation`
  (edit, remove, add), `test_redo_recovered_bead_must_carry_the_reserved_recipe` (text,
  digest) and `test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered` expect
  the hold reason `changed`; it is now `task changed`.
- `tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft`
  expects `destination not dispatchable`; it is now `store visibility unknown`.

Fix: confirm the new reasons are the intended ones (docs/dispatch.md says they are) and
update the expectations. Reproduce in a source-backed venv (see bob-cli-11m):
`.venv/bin/pytest tests/test_reactions.py tests/test_mirror_tooling.py`.

---

\## CI failure

- **Node:** `tests/test_reactions.py::test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered (+7, sase-bob repo)`

Fails on every run of an unmodified 9d6a293 tree locally and in CI run 50925095413; each is a fixed string or version comparison.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-126: sase-bob main is red: 8 tests still expect hold reasons and ledger schema from before 9d6a293 [open]"]
```
