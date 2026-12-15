# Bead: bob-cli-h1 — Past-offset Pomodoro starts after midnight write yesterday's time into today's note (=-3 x at 00:05 → 2350-0005)

[Bead Pages](../README.md) / bob-cli-h1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.38.cld` · **Size:** small
**Created:** 2026-11-04 09:59:11 EST · **Closed:** 2026-11-17 21:35:29 EST

## Description

\## Bug

- **Location:** `src/native/capture/pomodoro_start.rs:14 compute_pomodoro_start_range (start_block_minute wraps mod 1440)`

On a scratch vault with today's note `2026/20261104.md` whose `## Pomodoros` holds an open `- [ ] () — FIX` placeholder:

\```bash
BOB_DAY_FILE=<vault>/2026/20261104.md BOB_NOW="2026-11-04 00:05:00" \
  bob capture -b <vault> -- '=-3 x'
\```

prints `started FIX 2350-0015 (25m)` then `closed FIX 2350-0015 → 2350-0005 (15m, −10m)` and writes `- [x] (**2350-0005** [t:: 15m]) — FIX` into the 2026-11-04 note. That session actually started at 23:50 on 2026-11-03. Reproduced on master d216f7eb (grammar 10).

Root cause: `compute_pomodoro_start_range` (src/native/capture/pomodoro_start.rs:14) takes `start_block_minute` (src/native/capture/meet_event_run.rs:200), which can be negative when `now − 5·offset` crosses midnight, and formats it modulo 1440 instead of refusing. Every past-offset start (`=N-M`, `=name@N-M`, link starts with `=N-M`) is affected. Likely fix: refuse a start whose block minute is negative, with a teaching error naming the largest offset that stays on today (the same rule proposed for `x=` in research:202611/past_pomodoro_x_equals__cld.md §A7).


Silent misdating of ledger history. Stats' date-aware coordinates read a wrapped `2350-0005` row in today's note as tonight 23:50→00:05 tomorrow, so worked minutes land on the wrong evening. That can also produce false `clock_overlap` health warnings against tonight's real sessions. Only captures in the first minutes after midnight that use an offset start are affected.

## Notes

[2026-11-18T02:35:29Z · bob-cli-my.3] Refused past-midnight starts in compute_pomodoro_start_range (src/native/capture/pomodoro_start.rs): start_raw<0 returns usage error naming wrapped HHMM and max offset (=-3 at 00:05 teaches =-1). Verified bare/named/task-link/chain refuse atomically with no writes, dry-run parity, =-1 boundary starts 0000, = at 00:00 and 23:58 overnight end still work, overflow keeps too-large error. New CLI test capture_pomodoro_start_refuses_past_midnight_offset passes; start/MEET/past suites and just check green. Docs contract updated in docs/capture.md.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-h1: Past-offset Pomodoro starts after midnight write yesterday's time into today's note (=-3 x at 00:05 → 2350-0005) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mr.land--2][1] | Need T2 candidate notes and triage | 3 |
| read-by | [agent:bob-cli-my.3][2] | verify h1 still open before closing after midnight-dating fix | 3 |
| read-by | [agent:bob-cli-my.land][3] | Verify original defect and every task note against phase completion | 2 |
| read-by | [agent:research.3b.cdx][4] | Compare active epic scope with high-impact correctness and CI task candidates | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-my.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
