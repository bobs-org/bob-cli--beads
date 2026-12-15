# Bead: bob-cli-tg — Warm read-only bob capture-session --stdio for capture keystroke lanes that still miss their budgets

[Bead Pages](../README.md) / bob-cli-tg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Size:** large
**Created:** 2026-12-03 03:42:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jg][1] | Archive pair-index latency is part of the capture-related cost the session gate measured; profile it before attributing the remainder to per-process setup |
| related | [bead:bob-cli-u8][2] | Capture keystroke lanes (capture-related, [[ picker) are tracked there; this task covers walks/refs/reconcile scans |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jg/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u8/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a warm, read-only `bob capture-session --stdio` transport for Bob Mac Capture's per-keystroke read lanes. It would be a new frozen `capture-*` sibling that carries the existing argv and returns exact CLI stdout bytes. It covers read lanes only (`capture-parse`, `capture-complete`, `capture-rewrite`, `capture --dry-run`, `capture-related`, `capture-targets`), falls back to spawning, ships with a byte-parity suite, and keeps submit a fresh `bob capture`.

Evidence. Proposed by bob-cli-t1.14 (accept phase of epic bob-cli-t1), PROPOSED FOLLOW-UP note #1: the epic's session gate was NOT met. Athena release floors after the epic, which the Mac can only exceed:
- `capture-related` 302/316 ms p50/p95, against its 50 ms gate (decisions:similar-tasks-are-a-settled-heads-up);
- `[[` picker first open 697/739 ms;
- `~` and `&` 126–136 ms;
- `+`, `:`, and `/` 138–152 ms;
- the last three against the 100 ms picker-first-open budget.

Per-row Mac baselines are in the 2026-12-02 bench artifact file:explicit:3e7c8382ada5351168a964ac. The frozen budgets and athena floors are in docs/develop/capture-performance.md (Accept section).

First step (plan-first). Profile `capture-related` and `[[` on a release build before you design. You must confirm that per-process setup (vault walk, stat sweep, vault_cache decode) dominates rather than a remaining algorithmic cost. The plan's gate requires that attribution, and t1.14 asserted it without a profile. If an algorithm dominates instead, fix that and do not add the session.

Constraints:
- decisions:capture-keystrokes-have-latency-budgets (its "Reopens when" clause names this gate);
- decisions:mac-capture-is-a-thin-client: a session needs its own decision record that partly supersedes the record's "daemon judged premature" alternative;
- additive JSON only, and no version or changelog edits (decisions:bob-cli-releases-ride-a-daily-train).


The epic bob-cli-t1 plan deferred the warm session behind the accept phase's gate as a proposed follow-up only ("Deferred and rejected: The warm bob capture-session is deferred behind accept's gate"). It requires a new transport, a new decision record, and Mac-side client work that no t1 phase was scoped to do.

## Notes

[2026-12-10T21:14:19Z · bob-cli-wm.land] Related Mac evidence (bob-cli-wm land agent, from bob-cli-wm.4 note #1): on the 8 GB M1 over SSH (installed bob at master 1fdef9b1, temp config/cache, live vault, 20 runs + 3 warmup), every 'bob capture-complete' route lane spawns at ~155 ms p50 / 161-176 ms p95, unscoped @ included (154.9/163.7 ms) and every @1-@7 route-scope lane within ~2% of it. Scoping adds nothing measurable; the per-process plus snapshot floor alone misses the 50 ms Mac p95 keystroke budget for every route lane. This is input for the profiling step, not a profile: per-process setup was not split from algorithmic cost.

## +1 Evidence

> **+1** by `bob-cli-t1.15.land` · 2026-12-03 09:02:42 EST
> **Observed since:** 2026-12-03 08:54:44 EST
>
> Forwarding bob-cli-t1.15.3 note #1 and budget proposal #3 after auditing Mac artifact file:explicit:6091c23139c9cd56cba49a34 (bob-cli 1b566fd6, 5 warm runs): capture-related p50 226.6/p95 230.3 ms; [[ p95 526.9; ~ 96.7 and & 84.7 now meet 100 ms; + 106.2, : 105.4, Go To 101.9 still miss. Route @ first-open p95 147.0 also needs profiling within this same capture-complete transport investigation; do not assume spawn cost without attribution. These are subprocess timings, not app paint. No separate warm-session task is needed.
>
> **References:** file:explicit:6091c23139c9cd56cba49a34

> **+1** by `bob-cli-tk.land` · 2026-12-03 12:09:49 EST
> **Observed since:** 2026-12-03 11:47:56 EST
>
> Forwarding bob-cli-tk.1 PROPOSED FOLLOW-UP #3 (triaged by the bob-cli-tk land agent): the Go To (complete-slash) picker first open still misses the 100 ms picker-first-open budget after grammar 43 moved Go To back to '/'. athena release p95 143.5 ms on 2cd09bff vs 146.9 ms on base 1b566fd6 (603 rows, 257 KB, isolated build dirs, BOB_DIR=~/bob). The sigil reversal neither caused nor changed it; same transport/setup cost this task's profiling step must attribute. Note bench_capture now discovers '/' for task_goto again, so complete-slash A/B works between grammar-41 and grammar-43 bobs (only grammar-42 bobs use '\').

> **+1** by `bob-cli-s9.land` · 2026-12-04 03:44:46 EST
> **Observed since:** 2026-12-04 03:19:33 EST
>
> From bob-cli-s9 landing (proposed by bob-cli-s9.18 notes #6 and #9, earlier bob-cli-s9.10 note #3): after the s9 vault cache landed, the Mac (installed bob d1418cf1, 30 runs after 2 warmups, vault unchanged, 2026-12-04) still measures capture-related median 224 / p95 243 ms; athena master 410ab8984 median 300 / p95 320 ms, against the 50 ms budget. Attribution evidence for this task's profile-first step: on the Mac capture-parse runs 8.4 ms and capture --dry-run 9.1 ms median, so per-process spawn is not the cost. s9.10.1's warm athena profile put it in snapshot load ~135 ms (walk 28, namespace stat+JSON decode 75, fact rebuild 32), AlbumRegistry::from_snapshot 55 ms, archive pair census 88 ms (bob-cli-jg), done-archive reads 24 ms. Full report: file:explicit:00ca4858749a729504962b97.
>
> **References:** file:explicit:00ca4858749a729504962b97

## References

- file:explicit:3e7c8382ada5351168a964ac
- file:explicit:6091c23139c9cd56cba49a34
- file:explicit:00ca4858749a729504962b97

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tg: Warm read-only bob capture-session --stdio for capture keystroke lanes that still miss their budgets [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tk.land][1] | Check whether tk.1 note #3 complete-slash budget miss is covered by the warm capture-session task | 1 |
| read-by | [agent:bob-cli-wm.land][2] | Check whether wm.4's M1 subprocess-floor measurement belongs on this warm capture-session task | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.land/README.md

<!-- sase:referenced-by:end -->
