# Bead: bob-cli-17 — sase gate wait timeout leaves the gate pending and cancel\_gate blocks on .response.lock

[Bead Pages](../README.md) / bob-cli-17

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15.land/README.md) · **Size:** large
**Created:** 2026-08-26 10:19:50 EDT · **Closed:** 2026-08-27 09:47:14 EDT

## Description

\## Bug

- **Location:** `sase gate wait/cancel path (`sase gate` wait timeout handling and `cancel_gate`'s `.response.lock` acquisition)
`

\## Repro

Observed twice while running epic phase bob-cli-15.2 (rootreclaim):

1. Create a confirmation gate via `/sase_gate` (e.g. `custom-2509bf01-2ff3-403e-9b25-ffd9846981da`).
2. Wait on it until the wait exceeds `gate_timeout_seconds`.
3. Interrupt the wait with Ctrl-C.

`cancel_gate` then blocks on `.response.lock` and never completes, so the gate is left
in `pending` forever rather than being cancelled. A second gate in the same phase
(`custom-e19c8d1e-93cc-4ed4-91d7-de6f578f524e`) timed out with no selected option.


\## Impact

Blocks agents that gate destructive work. Phase bob-cli-15.2 was blocked twice and could
not close until a third gate (`custom-18b515e9-ad74-4646-965b-93120c3271cd`) was approved
manually. Leaked `pending` gates also accumulate as stale confirmation requests for the
project owner.

Proposed by bob-cli-15.2 as a `PROPOSED FOLLOW-UP:` note; filed by the bob-cli-15 land agent.

## Notes

[2026-08-27T13:47:14Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified against the sase repo at master eaf4ea891. src/sase/notification_gates/executor.py:61 now defines CANCEL_LOCK_TIMEOUT_SECONDS = 5.0 with the comment 'Bound on how long cancel_gate waits for .response.lock. An approved option command holds that lock for its full runtime, so an untimed wait here reproduces a cancellation that hangs behind it indefinitely (bead bob-cli-15.2 note #2)' -- naming the exact note this bead was filed from. cancel_gate (line 461) takes lock_timeout_seconds: float | None = CANCEL_LOCK_TIMEOUT_SECONDS and passes it to file_lock(bundle_path / '.response.lock', timeout=lock_timeout_seconds) at line 476. Commit 00bb5a082 ('fix(notification-gates): bound cancel_gate lock acquisition with a timeout') landed 2026-08-26 14:18 EDT, about four hours after this bead was filed. Since 'the gate is left in pending forever' was a consequence of that hang, both halves of the reported defect are addressed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17: sase gate wait timeout leaves the gate pending and cancel_gate blocks on .response.lock [closed]"]
```
