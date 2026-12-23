# Bead: bob-cli-14f — Mac item-start hash tip test sometimes times out on the legacy grammar case

[Bead Pages](../README.md) / bob-cli-14f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.land/README.md) · **Size:** large
**Created:** 2026-12-23 07:31:35 EST

## Description

Low priority. Mac Capture still uses Apple silicon. Check ordering between the fake capture-rewrite reply and list presentation in Tests/BobMacCaptureTests/CaptureAliasTipPanelTests.swift:683-719. The legacy dot tip and position were nil and the rewrite argv assertion failed after the timeout. a9551d7d added a 150 ms delay. Check current coverage after the alias work in bob-cli-12c.1.3 and preserve both supported behaviors if still applicable.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureAliasTipPanelTests.swift::testItemStartHashShowsBackslashTip`
- **Repro:** `python3 -B Scripts/ci-test-shards run 1 --hang-samples "$RUNNER_TEMP/test-hang-1" --output "$RUNNER_TEMP/shards/test-shard-1"`

Intel tree c54ef761 failed 1/4 times. Run 51289153597 shard 1 timed out at line 712 in 9.606 s. Shard 1 passed in 51277228740, 51277243789 and 51292164084. Shards ran serially on each Mac. No isolated reproduction or Apple silicon failure observed in this trial.

## References

- file:explicit:002e2194a767bd5691760aa7

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14f: Mac item-start hash tip test sometimes times out on the legacy grammar case [open]"]
```
