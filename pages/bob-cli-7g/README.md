# Bead: bob-cli-7g — Treat pomodoro\_start\_timing like pomodoro\_start\_task in Mac closePendingTrim

[Bead Pages](../README.md) / bob-cli-7g

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0zy--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0zy.md) · **Size:** small
**Created:** 2026-10-13 11:35:52 EDT · **Closed:** 2026-11-17 11:08:15 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-28][1] | Trailing-@ tale plan step 9 follow-up for the new pomodoro_start_timing need |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-28/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Bob Mac Capture should treat the new pomodoro_start_timing need like pomodoro_start_task in CapturePanelModel.closePendingTrim, so a dangling =#bugs@ previews calmly instead of flashing Bob's execution error for one keystroke. New need value is additive ([String]-decoded needs); no bob-mac-capture change was made in this tale per the plan non-goals.

Why out of scope: the trailing-@ tale explicitly excludes bob-mac-capture code changes; this is the deferred Mac-side handling of the additive JSON contract.

---

\## Feature proposal

Treat pomodoro_start_timing like pomodoro_start_task in CapturePanelModel.closePendingTrim

The trailing-@ tale explicitly excludes bob-mac-capture code changes (non-goals); this is the deferred Mac-side handling.

## Notes

[2026-11-17T16:08:15Z · 1dh] No longer applicable: 79709fed (epic bob-cli-ha) retired the =#X@ timing spelling and with it the pomodoro_start_timing need; PomodoroStartTiming no longer exists in src and bob never emits that need, so the Mac closePendingTrim has nothing to handle. Verified during 2026-11-17 bead triage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7g: Treat pomodoro_start_timing like pomodoro_start_task in Mac closePendingTrim [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bw--code][2] | Need the candidate report: Mac pending-row copy may overlap the star-bullet follow-up | 1 |
| read-by | [agent:gp.f0--code][3] | Need candidate for closePendingTrim | 1 |
| read-by | [agent:research.3b.cdx][4] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bw.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.f0.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md

<!-- sase:referenced-by:end -->
