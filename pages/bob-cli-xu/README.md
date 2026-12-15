# Bead: bob-cli-xu — bob-mac-capture CI test watchdog kills the healthy suite at 20 minutes on slow runners

[Bead Pages](../README.md) / bob-cli-xu

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-xr.land` · **Size:** small
**Created:** 2026-12-14 01:22:03 EST

## Description

The bob-mac-capture CI `Test` step kills `swift test` after 1200 s. The full suite now needs about 930-1110 s on a normal hosted runner, so an ordinary slow runner crosses the limit and the run goes red although nothing hangs.

Found by the bob-cli-xr land agent on the epic's last Mac commit, 41d71db8.

Root cause (confident): the watchdog in `.github/workflows/ci.yml`, step `Test`, `if (( SECONDS - started_at >= 1200 ))`. It was sized for hangs when the suite was shorter. The step's own `timeout-minutes: 45` also has to cover the test build.

Suggested fix: raise the limit so it stays well above the suite (for example 1800 s, checking it still fits the 45-minute step), or make the watchdog measure silence (no new test output for N minutes) instead of total time. Keep the hang sampling. Update `docs/develop/ci.md` if it states the number. A separate, larger option is to cut suite time: RefsPanelModelTests and CapturePanelModelTests are the slowest classes at about 65-75 s each.

---

\## Flake report

- **Test:** `.github/workflows/ci.yml::Test`
- **Repro:** `gh run view 49219209413 -R bobs-org/bob-mac-capture --attempt 1 --log-failed`

1 failure in 2 observations of the same tree. Run 49219209413 attempt 1 (41d71db8, 2026-12-14) was terminated at 1204 s of test time with 6,097 tests passed, 0 failed, and the next test only just started. Run 49214821935 (snapshot eadf49d2, the same tree f067b658) passed all 6,424 tests in 1111.6 s.

Suite time on earlier green runs: 943 s (48507414144, 6,227 tests), 1006 s (49018336938, 6,386), 928 s (49165620821, 6,386), 1071 s (49177452215, 6,408), 1045 s (49182137283), 1052 s (49204295051). Epic bob-cli-xr added about 14 s of that; runner speed alone moves the total by more than 100 s. CI runs the suite serially.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xu: bob-mac-capture CI test watchdog kills the healthy suite at 20 minutes on slow runners [ready]"]
```
