# Bead: bob-cli-17z — bob-plugins bank-cards tests fail over half the time: settleWrite asserts before the 1 ms revalidate timer fires

[Bead Pages](../README.md) / bob-cli-17z

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17x--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17x.md) · **Size:** small
**Created:** 2026-12-26 12:42:21 EST

## Description

`scripts/test-ledger-tools-bank-cards.cjs` fails more than half the time when run alone, on a tree nobody changed.

**Cause.** `settleWrite()` (line 974) runs `drain()` 20 times and then asserts that `plugin.bankRevalidateTimer` is null. `drain()` only turns the event loop. The revalidate timer is a real `setTimeout` of 1 ms, so when 20 turns take less than 1 ms the timer has not fired yet and the assertion fails. A slower or busier host hides it.

**Fix.** Make `settleWrite()` wait for the state it asserts: keep draining until the timer is null and `plugin.bankFlights` is empty, with a bounded deadline so a real hang still fails with the same assertions. Do not raise the loop count or add a fixed sleep. Only the test file should change.

**Check.** Run the file 30 times in a row alone, and once more while the full unit suite runs. All runs pass.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-bank-cards.cjs::cards-follow-day-headings-month-notes-and-the-hub-color`
- **Repro:** `for i in {1..10}; do node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-bank-cards.cjs; done`

Repo: bob-plugins, at 9166f61 (Bob Ledger Tools 1.221.0), unchanged tree.

- Run alone, 10 times in a row on an idle-enough 64-core Linux host: 6 runs failed, 4 passed. An earlier set of 8 runs failed 5 times.
- It also failed once in a full sharded unit run, then passed in the next one.
- "a recheck repaints no card or badge until something they show changes" fails the same way, less often.

Failure: `assert.equal(plugin.bankRevalidateTimer, null)` in `settleWrite()` (line 976) gets a live `Timeout` with `msecs: 1`.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17z: bob-plugins bank-cards tests fail over half the time: settleWrite asserts before the 1 ms revalidate timer fires [ready]"]
```
