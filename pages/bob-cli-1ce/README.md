# Bead: bob-cli-1ce — stats\_tallies fixture test fails on machines that are not on UTC

[Bead Pages](../README.md) / bob-cli-1ce

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.land/README.md) · **Size:** small
**Created:** 2027-01-02 10:52:04 EST

## Description

Proposed by bob-cli-1by.1.3 (note 1) and triaged by the bob-cli-1by.1 land agent.

`tests/cli/stats_tallies.rs::reports_match_the_fixtures_the_plugin_copies` compares whole
reports with `tests/fixtures/tallies/period-open.json` and `stats-days.json`. Both hold
`"as_of": "2026-12-31T09:00:00+00:00"`. The helper `Fixture::text_at`
(`tests/cli/stats_numbers.rs:76`) sets `BOB_NOW` but not `TZ`, and `as_of_rfc3339`
(`src/native/stats/span.rs:202`) falls back to the host's timezone. On athena
(America/New_York) the report says `-05:00`, so the test always fails there and
`sase tool run check` is red. apollo and GitHub's runners are on UTC, so they pass.

The test came with 0d121336d.

**Fix.** Set `TZ=UTC` in `Fixture::text_at`, as `tests/cli/support.rs:957` does. Then run the
CLI suite once with `TZ=America/New_York` to find other tests like it.

---

\## CI failure

- **Node:** `tests/cli/stats_tallies.rs::reports_match_the_fixtures_the_plugin_copies`

It fails every time on a host in America/New_York and passes every time with TZ=UTC, on the same binary.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ce: stats_tallies fixture test fails on machines that are not on UTC [open]"]
```
