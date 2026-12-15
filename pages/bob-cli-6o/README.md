# Bead: bob-cli-6o — Daily Stats snapshot kind: nightly lane sizes and walk-due-at-start

[Bead Pages](../README.md) / bob-cli-6o

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6l.land` · **Size:** large
**Created:** 2026-10-11 17:30:58 EDT

## Description

Proposed by bob-cli-6l.6 (note #1); listed under "Later" in plan:202610/daily_stats.md and docs/stats.md.

Daily Stats derives every metric at read time from what the vault keeps, so point-in-time state the vault forgets cannot be charted: lane sizes (Pending, Next, Ready) at end of day and the ]s walk's due count at the start of the morning. Add a `snapshot` metric kind whose values `bob nightly` records once per day (append-only, per host, like the review journal under `.bob/stats/`), with readers in src/native/stats/ treating days before the first snapshot as not_tracked and gaps as missing (never zero). Needs: a storage contract in docs/stats.md, a vault .gitignore allowlist entry, nightly writer, engine kind + config params, golden fixture coverage, and Stats page panel choice.

---

\## Feature proposal

Add a snapshot metric kind recorded once per day by bob nightly (lane sizes at end of day, ]s walk due at start) and charted by bob stats and the Stats page.

plan:202610/daily_stats.md lists the snapshot kind under Later and Out of scope; v1 derives everything at read time.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6o: Daily Stats snapshot kind: nightly lane sizes and walk-due-at-start [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
