# Bead: bob-cli-1a7 — sase test\_a\_pinned\_claim\_stays\_and\_stays\_pinned fails on hosts up for more than 14 days

[Bead Pages](../README.md) / bob-cli-1a7

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 10:44:57 EST

## Description

Proposed by `bob-cli-19n.1.3` (note 2), triaged by the `bob-cli-19n.1` land agent.

In the sase repo this test fails on any host that has been up for more than 14 days. The phase saw it on apollo (up 80 days) on clean master `ca13106c9f`.

Cause: `_reserved_claim_exceeds_ttl()` in `src/sase/ace/scheduler/stale_running_sweep.py` compares the real `current_boot_time_utc()` with `workspace.held_claim_ttl_days` (14 by default). The test fakes a boot but does not stub that clock, so the claim looks 80 days old and is released. The next test in the file, `test_a_claim_is_held_from_the_restart_and_not_forever`, does stub it.

Fix: stub the boot time in this test, or let the `machine.boot()` fixture do it for the whole file. CI does not see the failure, because its machines are always freshly booted.

---

\## CI failure

- **Node:** `tests/test_reboot_claims_cleanup.py::test_a_pinned_claim_stays_and_stays_pinned`

It reads the host's real boot time, so it fails every time on a host up for more than 14 days and passes on a fresh one.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a7: sase test_a_pinned_claim_stays_and_stays_pinned fails on hosts up for more than 14 days [open]"]
```
