# Bead: bob-cli-wr — Measure scoped route-menu and route-scope expansion latency on the Mac against the 50/100 ms capture lanes

[Bead Pages](../README.md) / bob-cli-wr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-we.land` · **Size:** small
**Created:** 2026-12-10 13:35:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tq][1] | Owner-assisted in-app Scripts/capture-perf-report session; the scoped-route lanes can share that session |
| related | [bead:bob-cli-wm][2] | Sibling epic adds @4-@7 scoped lanes with the same Mac-measure follow-up |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tq/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wm/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Measure the scoped route lanes on the Mac. Epic bob-cli-we (digit route scopes) and the sibling epic bob-cli-wm (@4-@7) send every scoped route keystroke (@1, @1z, @2, @2py, @3s, and later @4-@7) through a `bob capture-complete` process spawn, on purpose: bob-mac-capture `cachedRouteCompletion` defers `route_scope` spans to bob (ccf7b47d) instead of answering from the warm route cache. Expansion (`typeExpansionApplied`) and the album/prose continuation menus (record_target after `dir/`, section menu after `stem#`) ride the same lanes.

Governing budgets (decisions:capture-keystrokes-have-latency-budgets): `capture-complete` route keystroke <= 50 ms Mac p95, picker first open <= 100 ms. The epic plan (plan:202612/capture_digit_route_scopes.md, Latency) says Mac acceptance must be measured on the Mac. Athena or apollo numbers never qualify, and no phase could run a Mac session. Apollo release process-spawn evidence (commit bodies 983b5134, 91f1a2dd, db436aa3): scoped p50 ~310-580 ms depending on cache warmth, within noise of unscoped `@`. So scoped is no slower than the unscoped lane, but nothing shows the Mac budget is met.

Do this:
1. On the Mac (sase/memory/tailnet.md), run `scripts/dev/bench_capture` against the installed bob for `@`, `@1`, `@1z`, `@2`, `@2py`, `@3s`, plus `@4`-`@7` once bob-cli-wm.5 enables them. Record p50/p95 and process counts.
2. With Bryan (use /sase_questions to arrange it), collect `Scripts/capture-perf-report` for interactive typing of the same queries, `.1z`, and accepting an album and a prose row. This may share the owner-assisted session with bob-cli-tq.
3. Record the numbers against the budgets. Report misses without redefining the budgets. If a lane misses, file the remedy (for example a warm scoped-route answer) as its own task.

Proposed by bob-cli-we.3 note #1, bob-cli-we.4 note #3, bob-cli-we.5 note #2, and bob-cli-we.6 note #2. Triaged by the bob-cli-we land agent.


The bob-cli-we plan lists "The Mac-measured bench for the new lanes, if no phase could run it" under Follow-ups (not in this epic). No phase had a Mac session, and the in-app report needs Bryan typing in the installed app, which agents must not install. The sibling plan bob-cli-wm lists the same follow-up for @4-@7.

## +1 Evidence

> **+1** by `bob-cli-wm.land` · 2026-12-10 16:14:06 EST
> **Observed since:** 2026-12-10 16:00:27 EST
>
> Corroborated by the bob-cli-wm land agent from bob-cli-wm.2 note #1 and bob-cli-wm.4 note #1 (both PROPOSED FOLLOW-UP: Mac-measure the @4-@7 task-home scope lanes). @4-@7 are now enabled on every host (bob-cli-wm.5, chezmoi cc24028a), so the @4-@7 rows in step 1 can run now. Evidence so far: apollo release process-spawn A/B (db436aa3 body) has bare @4-@7, @4mon, @6sase, @7cash within +/-2.5% p50 of base. bob-cli-wm.4 measured only the bob subprocess lane on the M1 over SSH (read-only, temp config/cache, live vault, 20 runs + 3 warmup). Every lane is ~155 ms p50 / 161-176 ms p95, unscoped @ included (154.9/163.7): @4 154.6/161.6 (38 rows), @5 155.8/175.8 (27), @6 156.7/163.4 (47), @7 154.8/162.4 (18), @6sase 155.6/167.0, @7cash 154.5/168.7. Scoping adds nothing measurable, but the process+snapshot floor misses the 50 ms p95 keystroke budget for every lane, scoped or not. The in-app GUI lanes (header, legend, crumb rows; keystroke-to-menu and picker-first-open) are still unmeasured because no agent can drive the Bob Mac Capture GUI.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wr: Measure scoped route-menu and route-scope expansion latency on the Mac against the 50/100 ms capture lanes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wm.land][1] | Related sibling epic; check overlap with wm landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.land/README.md

<!-- sase:referenced-by:end -->
