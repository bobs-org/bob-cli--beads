# Bead: bob-cli-dv — test\_lsp\_store\_rechecks\_after\_waiting\_for\_identity\_lock flakes when fake cargo finishes before the second store contends

[Bead Pages](../README.md) / bob-cli-dv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-dp.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dp.land.md) · **Size:** small
**Created:** 2026-10-28 15:19:51 EDT · **Closed:** 2026-10-28 16:45:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-dt][1] | Same SASE governed check 5d1634e22bc172fe358db97b9279961f; dt is the deterministic Symvision private import, this is the independent lock-wait flake |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dt/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_sase_core_wheel_cache_tool.py::test_lsp_store_rechecks_after_waiting_for_identity_lock`
- **Repro:** `sase tool run check` in the opened SASE checkout (failure is load-dependent; isolated reruns of the node pass)

The test starts a first `store` subprocess with `FAKE_CARGO_DELAY=0.3`, waits until a cargo-count marker exists, then runs a second `store` and asserts `"Waiting for the shared build lock"` appears in the second process's stderr. Under parallel scoped pytest load the first fake cargo can finish before the second contends, so the waiter never sees the lock message (`AssertionError: 'Waiting for the shared build lock' in ''`). Isolated serial reruns of the same node on the same tree pass.

Root cause: the 0.3s fake-cargo delay plus a 5s marker poll is not enough contention when the suite is already loaded. Tighten the wait (hold the first process in cargo until the second is observed, or assert lock wait with a longer/deterministic hold) rather than suppressing the node.

---

\## Flake report

- **Test:** `tests/test_sase_core_wheel_cache_tool.py::test_lsp_store_rechecks_after_waiting_for_identity_lock`
- **Repro:** `sase tool run check`

Failed once under parallel scoped load of SASE governed check `5d1634e22bc172fe358db97b9279961f` (fmt/lint/mypy/pyscripts/docs/validate/committed-plans passed; test-scoped 1442 passed, this node failed). Isolated `sase tool run test` of the same node on the same tree passed 3/3: `d79366e7627ad5290e34d797cb5c6a7a`, `f02021819c78b654a26d3739e330ddeb`, `6d94f3e4d28d96bbaf830bde9189b048`. Serial pass rate 3/3; parallel fail rate 1/1 observed in that check. B5 nested-validation edits do not touch this test or the wheel-cache lock path.

## Notes

[2026-10-28T20:45:38Z · bob-cli-dw.land] Resolved by epic bob-cli-dw phase dw.2, sase commit 9800057140. fake_cargo now has a FAKE_CARGO_RELEASE handshake: the first store stays in cargo until the second store prints 'Waiting for the shared build lock', so the lock wait is deterministic instead of a 0.3s race. The node is not suppressed. Lander found a coverage regression in that commit: the second store no longer received FAKE_CARGO_COUNTER, so the final counter == 'build' assertion could not detect a rebuild by the waiter. A mutation that disables the post-lock _cached_artifact recheck passed the committed test. The landing fix gives both stores the counter, and the same mutation now fails with 'buildbuild' != 'build' (sase tests/test_sase_core_wheel_cache_tool.py, committed with this landing). Fixed node: 3/3 serial, 8/8 concurrent, and 2/2 xdist -n 8 whole-file runs (11 passed each). Governed check 3b58ef8eb1bd8498480675b58b13b724 passes fmt, ruff, and mypy; its only failure is the pre-existing symvision set bob-cli-dy.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dv: test_lsp_store_rechecks_after_waiting_for_identity_lock flakes when fake cargo finishes before the second store contends [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dw.2][1] | Need the lock-wait flake evidence and acceptance before changing the sase test | 1 |
| read-by | [agent:bob-cli-dw.land][2] | Need task status and notes to close it with evidence for epic bob-cli-dw landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
