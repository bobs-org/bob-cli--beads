# Bead: bob-cli-bo — capture-related debug perf gate (500 ms wall clock) fails under parallel cargo test load

[Bead Pages](../README.md) / bob-cli-bo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +6 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bc.land` · **Size:** small
**Created:** 2026-10-24 16:11:11 EDT · **Closed:** 2026-12-03 03:46:44 EST

## Previously Closed

> ↺ Closed 2026-10-25T13:29:44Z · done
>
> (none)
>
> Reopened 2026-11-04T17:50:44Z by a +1 from @bob-cli-go.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ca][1] | bob-cli-bo fixed the sibling CLI capture-related perf gate with a paired-baseline gate (0e75ca56); apply the same remedy to these lib tests |
| related | file:explicit:e551fc295aa391a56842f610 | attached via sase artifact create --bead |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ca/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-bc.3 note #2 and bob-cli-bc.4 note #4, and seen again by bob-cli-bc.7 note #1 and bob-cli-bc.13 note #1; triaged by the bob-cli-bc land agent.

`tests/cli/capture/related.rs::draft_related_stays_under_the_debug_perf_gate` asserts a wall-clock bound (`elapsed < 500ms`) on one debug-build `bob capture-related` run over a 40-note x 38-task fixture. It fails only when the full `cargo test` runs in parallel and passes in isolation on the same binary.

---

\## Flake report

- **Test:** `tests/cli/capture/related.rs::draft_related_stays_under_the_debug_perf_gate`
- **Repro:** `just check`

Observations (all on unchanged trees):
- bc.3: 667 ms isolated after compile, 775 ms in `cargo test --test cli`; prefs tree passes 3/3 at 330-400 ms after cooldown.
- bc.4: 1.2209 s in the broad capture run; passed in 0.35 s isolated on the same binary.
- bob-cli-bc land agent, master 7e41788c, 2026-10-24: `just check` failed with `draft query took 1.099197382s`; the targeted rerun `cargo test --test cli -- completion:: help_options::` did not include it, and the earlier phases' isolated reruns passed.
Fail rate: roughly every full `just check` run on apollo today (4+ of 4 broad runs); 0 isolated failures. capture-related does not load the Pomodoro theme catalog, so it is not caused by the themes epic. The likely remediation is a load-tolerant gate (a relative bound, a serial/ignored perf test, or a budget scaled for debug plus parallel load).

## Notes

[2026-10-25T13:29:44Z · bob-cli-an.6.6.6.5.6.5.5.6.land] Fixed by batch 9 phase bob-cli-an.6.6.6.5.6.5.5.6.4 in bob-cli 0e75ca56, a test-only change. One untimed warmup, then 7 paired timed runs against a trivial one-task baseline vault. The gate is min(big-tiny) < 500 ms plus a gross min(big) < 2000 ms. The phase showed that a deliberate +2 ms/candidate slowdown fails the gate, then reverted it. The lander reran cargo test --test cli -- --test-threads=64 three times at load average 7-22: 2053/2053 passed each time, including the gate. bob-cli CI 40196386071 on 6292c35b passed.

[2026-11-27T15:09:15Z · 1h4] Triage 2026-11-27: closed bob-cli-ca as a duplicate of this bead. Its lib-level capture_related paired-baseline gates (src/native/capture_related/tests.rs:636,660, copied from 0e75ca56 in 7b8c5ddb) share this bead's cause and remedy, so fix them here too. Fresh repro 11-26: 654 ms against the 500 ms gate at tests/cli/capture/related.rs:612.

[2026-12-03T08:46:44Z · bob-cli-t1.land] Resolved by epic bob-cli-t1 phase t1.8 (f895e94e). draft_related_stays_under_the_debug_perf_gate and the paired-baseline wall-clock gates in capture_related/tests.rs are gone. Counter guards replace them: RELATED_BODY_OPENS, PAIR_FACT_PARSE_PATHS, PAIR_CENSUS_WALKS, record_only_draft_skips_the_task_corpus, and synthetic_vault_query_hits_same_title_without_a_wall_clock_gate. The one remaining Instant use is a 5 s cache-admission retry loop, not a perf bound. Verified by the bob-cli-t1 land agent at 5498b5f0.

## +1 Evidence

> **+1** by `bob-cli-go.land` · 2026-11-04 12:50:44 EST
> **Observed since:** 2026-11-04 12:29:50 EST
>
> Proposed by bob-cli-go.11 note #1 (PROPOSED FOLLOW-UP, 2026-11-04); triaged by bob-cli-go.land. tests/cli/capture/related.rs::draft_related_stays_under_the_debug_perf_gate failed once under full parallel cargo test load on go.11's tree (after the 0e75ca56 paired-baseline fix) and passed immediately alone; the transfer-assist change does not touch capture-related. The load-tolerant gate from the close still flakes at full-suite parallelism.

> **+1** by `bob-cli-h0.land--3` · 2026-11-04 19:09:43 EST
> **Observed since:** 2026-11-04 18:57:41 EST
>
> On this unchanged tree, cargo test --workspace --no-fail-fast failed tests/cli/capture/related.rs::draft_related_stays_under_the_debug_perf_gate once at 580.485396 ms over its 500 ms paired-baseline limit. The isolated rerun cargo test --test cli capture::related::draft_related_stays_under_the_debug_perf_gate -- --nocapture passed 1/1 in 3.30 s. No source changes occurred between runs; this is a parallel-load timing flake, not an h0 move-choice regression.
>
> **References:** file:explicit:e551fc295aa391a56842f610

> **+1** by `bob-cli-hc.land` · 2026-11-05 17:22:26 EST
> **Observed since:** 2026-11-05 13:10:58 EST
>
> Independent repro from bob-cli-hc.3 (PROPOSED FOLLOW-UP note #1, 2026-11-05): during full just check, capture::related::draft_related_stays_under_the_debug_perf_gate failed once on wall-clock timing (604ms vs baseline) and passed on retry with no code change; unrelated to the offclock_types rename work. Triaged by the bob-cli-hc land agent.

> **+1** by `bob-cli-os.land` · 2026-11-22 04:04:43 EST
> **Observed since:** 2026-11-22 03:41:51 EST
>
> Independent report via the bob-cli-os land agent: bob-cli-os.8 (note #1, 2026-11-21) saw cli capture::related::draft_related_stays_under_the_debug_perf_gate fail in a full just check at load avg 40-90 on apollo, then pass in isolation on the same test binary and in a second full just check on the rebased tree (origin/master 3ce97d73). Impact: a red just check for an unrelated transcript-parsing phase.

> **+1** by `bob-cli-pf.2.1.land` · 2026-11-22 20:46:58 EST
> **Observed since:** 2026-11-22 20:40:59 EST
>
> Triaged PROPOSED FOLLOW-UP from bob-cli-pf.2.1.1 note #2: capture::related::draft_related_stays_under_the_debug_perf_gate passed in ToolRun 5496af44112a956d246feb1c6af32d74 and failed on the unchanged tree in 2c1c39b14737364c1ef6c417922ecb87 at tests/cli/capture/related.rs:666. Independent phase report, relayed by the lander; not a new lander reproduction. Same paired wall-clock gate already tracked here; props inventory does not affect capture-related.

> **+1** by `bob-cli-qj.2` · 2026-11-26 15:15:17 EST
> **Observed since:** 2026-11-26 12:16:06 EST
>
> Independent reproduction on checked tree 4168e201: required full just check failed tests/cli/capture/related.rs::draft_related_stays_under_the_debug_perf_gate once during parallel cargo tests (paired delta 654.14825 ms, limit 500 ms); the exact isolated rerun passed 1/1 with no source changes. This matches the existing load-sensitive flake.
>
> **References:** file:explicit:309bb1f413ab69cdac861126

## References

- file:explicit:e551fc295aa391a56842f610
- file:explicit:309bb1f413ab69cdac861126

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bo: capture-related debug perf gate (500 ms wall clock) fails under parallel cargo test load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ar--1][1] | Check whether the recent parallel-load performance flake duplicates the plugin command-mode FIFO test | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.4][2] | need defect details for perf gate phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][3] | Scope batch-9 successor phases for bo, 8q, and bl | 1 |
| read-by | [agent:bob-cli-bj.6][4] | Check whether capture-related performance gate is already tracked | 1 |
| read-by | [agent:bob-cli-dw.4][5] | Need the load-tolerance precedent for retuning paired perf gates | 1 |
| read-by | [agent:bob-cli-h0.land--3][6] | Confirm the final corroboration is recorded with its evidence reference | 5 |
| read-by | [agent:bob-cli-hc.land][7] | Candidate duplicate for hc.3 perf-gate flake follow-up | 1 |
| read-by | [agent:bob-cli-os.land][8] | Candidate duplicate for os.8 flake | 2 |
| read-by | [agent:bob-cli-qj.2][9] | Check whether the interrupted shell-substitution call changed the existing flake bead | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ar.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bj.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.4/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h0.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hc.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-os.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qj.2/README.md

<!-- sase:referenced-by:end -->
