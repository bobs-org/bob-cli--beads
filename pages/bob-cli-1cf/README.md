# Bead: bob-cli-1cf — sase-bob CI is red since Dec 30: test\_handoff gets 'card state unavailable'

[Bead Pages](../README.md) / bob-cli-1cf

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.land/README.md) · **Size:** large
**Created:** 2027-01-02 10:52:22 EST

## Description

Found by the bob-cli-1by.1 land agent while checking CI of sase-bob 0ffb63e. The epic did not
cause it. This is in the sase-bob repository (`gh:bobs-org/sase-bob`).

`tests/test_handoff.py::test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse`
fails at line 153. After the switch to the approved launch, `gate_command("launch", "old-gate-id")`
should print `status: refused` with "launch authority moved to approved launch; nothing changed".
On GitHub's runners it prints `status: failed` with "card state unavailable; nothing changed".

It is the only failure in every failed run that was read: 2f6b54f5 (Dec 30), 4d28a450, ad79873d,
7909972c, b53d235f, 55f82005, d283e154, 5c1c06c6 and 0ffb63e4 (Jan 2). The other runs in that
time were cancelled, so sase-bob has had no green CI run since at least Dec 30, and a new failure
would go unseen. The suite passes on apollo, so look for something the runner lacks, such as a
file or a program that the card state is read from.

The root cause is not known yet.

---

\## CI failure

- **Node:** `tests/test_handoff.py::test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse`

It is the only failure in all nine failed CI runs read between Dec 30 and Jan 2, on Python 3.12 and 3.13.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1cf: sase-bob CI is red since Dec 30: test_handoff gets 'card state unavailable' [open]"]
```
