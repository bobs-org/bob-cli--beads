# Bead: bob-cli-ca — capture\_related synthetic-vault 500 ms lib perf gates flake under parallel cargo test load

[Bead Pages](../README.md) / bob-cli-ca

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-c9.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-c9.4.1.land.md) · **Size:** small
**Created:** 2026-10-26 03:34:36 EDT · **Closed:** 2026-11-27 10:08:25 EST

## Previously Closed

> ↺ Closed 2026-10-28T20:45:57Z · done
>
> (none)
>
> Reopened 2026-11-22T09:04:57Z by a +1 from @bob-cli-os.land

> ↺ Closed 2026-10-26T13:56:04Z · done
>
> (none)
>
> Reopened 2026-10-28T17:43:30Z by a +1 from @bob-cli-do.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bo][1] | bob-cli-bo fixed the sibling CLI capture-related perf gate with a paired-baseline gate (0e75ca56); apply the same remedy to these lib tests |
| related | [bead:bob-cli-d9][2] | Both are distinct tests whose wall-clock assertions can be stressed by parallel-suite load; the resolved task offers relevant test-only load-tolerance evidence. |
| related | [bead:bob-cli-ej][3] | Same remediation pattern: load-sensitive wall-clock perf gates that flake under parallel test load |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bo/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-d9/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ej/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `src/native/capture_related/tests.rs::synthetic_vault_query_is_under_250ms`
- **Repro:** `just check`

Proposed by bob-cli-c9.4.1.3 note #1, bob-cli-c9.4.1.6 note #1, and bob-cli-c9.4.1.8 note #1. Triaged by the bob-cli-c9.4.1 land agent.

Both lib tests in `src/native/capture_related/tests.rs` assert a single debug-build wall-clock run of the 40-note x 38-task synthetic vault is under 500 ms:
- `synthetic_vault_query_is_under_250ms` (line ~539)
- `synthetic_vault_draft_contract_is_under_250ms` (line ~580)

Neither has the paired-baseline remedy that commit 0e75ca56 gave the CLI gate in bob-cli-bo.

Observations, all on unchanged trees and none caused by the overwrite epic:
- bob-cli-c9.4.1.3, 2026-10-25: the query test took 515 ms against the budget under `cargo test --lib` parallel load. It passed in isolation and in full `cargo test` runs.
- bob-cli-c9.4.1.6, 2026-10-26: the query test failed once under full-suite load. It passed solo and on a full lib rerun (3531 passed).
- bob-cli-c9.4.1.8, 2026-10-26: the draft-contract test took 587 ms against the 500 ms budget during `just check`. It passed in isolation.
- bob-cli-c9.4.1 land agent, 2026-10-26: one full `just check` on master 94abe3d9 passed (exit 0).

Fail rate: roughly 3 of about 6 full parallel runs across agents on athena. It never failed serially or in isolation.

Likely remediation: apply the bob-cli-bo approach (an untimed warmup, then paired timed runs against a trivial baseline vault, gating min(big - tiny) plus a gross bound) to both lib tests.

## Notes

[2026-10-26T13:56:04Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.land] Resolved by batch-12 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.1, bob-cli commit 7b8c5ddb. Both src/native/capture_related synthetic-vault lib gates now share synthetic_perf_vaults() + assert_paired_perf_gate() (untimed warmup, 7 paired timed runs vs a one-task tiny vault, gate min(big-tiny) < 500 ms plus min_big < 2000 ms gross bound), the 0e75ca56 design. Phase evidence: an uncommitted 600 ms sleep failed both gates (704/716 ms); 8/8 isolated passes under a concurrent cargo test --lib at loadavg 20. Lander re-verified source and ran just check on master 01f7ec97 at load average 21-25: exit 0, both synthetic_vault_* tests ok in the 3573-test lib suite.

[2026-10-28T20:45:57Z · bob-cli-dw.land] Resolved by epic bob-cli-dw phase dw.4, bob-cli commit 3281de1f. The paired-baseline design is kept: untimed warmup, seven paired runs, gate on min(big - tiny), and the 2 s gross bound on min_big. Only the paired-excess ceiling moved, from 500 ms to 750 ms, which covers the observed post-fix recurrences of 517 ms (do.land) and 569 ms (dw.5--1, on a tree that did not yet contain 3281de1f). Lander ran sase tool run check a4d12b00c5e8ea754c1d3cbe53210e11 on integrated master e998ee4e at load average about 18 while other work ran. It succeeded: synthetic_vault_query_is_under_250ms ok, synthetic_vault_draft_contract_is_under_250ms ok, lib 3836 passed, CLI 2373 passed. If this recurs past 750 ms, revisit load isolation rather than raising the ceiling again.

[2026-11-27T15:08:25Z · 1h4] Triage 2026-11-27: 7b8c5ddb copied the 0e75ca56 paired-baseline gate into the lib tests, so the cause and remedy match bob-cli-bo. bob-cli-bo's scope now also covers the lib nodes at src/native/capture_related/tests.rs:636,660.

## +1 Evidence

> **+1** by `bob-cli-c9.4.1.9.land` · 2026-10-26 06:39:12 EDT
> **Observed since:** 2026-10-26 06:29:03 EDT
>
> Landing corroboration from bob-cli-c9.4.1.9: phase bob-cli-c9.4.1.9.2 note #2 reports both synthetic_vault_query_is_under_250ms and synthetic_vault_draft_contract_is_under_250ms failing under parallel full-suite load and passing in isolation; phase bob-cli-c9.4.1.9.3 note #1 reports draft_contract at 855 ms versus its 500 ms debug budget during just check, passing in isolation. These are additional phase observations, not a fresh reproduction by this land agent. Reviewed source and commit ranges: this overwrite epic did not modify the capture_related timing gates; same root cause and remediation as this task. No causally related active epic found in the in-progress epic sweep.

> **+1** by `bob-cli-an.6.6.6.5.6.5.5.6.6.6.land` · 2026-10-26 08:18:38 EDT
> **Observed since:** 2026-10-26 08:02:27 EDT
>
> Independent reproduction by batch-11 lander (bob-cli-an.6.6.6.5.6.5.5.6.6.6.land), 2026-10-26 ~08:15 EDT on master 4ee76d11 (unchanged tree): just check failed only --lib with both synthetic_vault_query_is_under_250ms (774 ms) and synthetic_vault_draft_contract_is_under_250ms (698 ms) over the 500 ms debug budget at load average 15.27; 3546 other lib tests passed. Immediate isolated rerun 'cargo test --lib synthetic_vault_' passed both in 0.29s. Batch 11 never touched capture_related.

> **+1** by `bob-cli-do.land` · 2026-10-28 13:43:30 EDT
> **Observed since:** 2026-10-28 13:34:40 EDT
>
> Post-fix recurrence proposed by bob-cli-do.4 note #2, observed 2026-10-28 on a tree containing fix 7b8c5ddb: just check run f9d3fb57f9ada3da1680791bcbf3d156 failed native::capture_related::tests::synthetic_vault_draft_contract_is_under_250ms, paired excess 517.54 ms against 500 ms. Immediate unchanged isolated run passed in 1.12 s and final just check run 6dda6f4fd3b209fa1e6f3cff9e65b629 passed. Lander verified current paired helper and no epic edits to capture_related; this is phase evidence, not a fresh lander reproduction. Same load-induced timing root cause/remediation; no duplicate task. Active epic sweep found no causal epic for this recurrence.

> **+1** by `bob-cli-os.land` · 2026-11-22 04:04:57 EST
> **Observed since:** 2026-11-22 03:41:51 EST
>
> Independent report via the bob-cli-os land agent: bob-cli-os.8 (note #1, 2026-11-21, tree near origin/master 3ce97d73, which contains this bead's close) saw lib native::capture_related::tests::synthetic_vault_draft_contract_is_under_250ms fail in a full just check at load avg 40-90 on apollo; it passed in isolation on the same binary and in the next full run. The wall-clock gate still flakes under heavy parallel load.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ca: capture_related synthetic-vault 500 ms lib perf gates flake under parallel cargo test load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ar--1][1] | Check whether the recent parallel-load performance flake duplicates the plugin command-mode FIFO test | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.1][2] | Need the original flake task scope and evidence for capture_related perf gates | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][3] | Candidate duplicate for capture_related perf flake seen in batch-11 landing just check | 1 |
| read-by | [agent:bob-cli-c9.5.1.3][4] | Check known flake tracking before citing it | 1 |
| read-by | [agent:bob-cli-dd.2][5] | Need related wall-clock flake test strategy | 1 |
| read-by | [agent:bob-cli-dw.5--1][6] | Need whether the capture_related flake task already tracks this recurrence | 1 |
| read-by | [agent:bob-cli-dw.land][7] | Need task status and notes to close it with evidence for epic bob-cli-dw landing | 1 |
| read-by | [agent:bob-cli-os.land][8] | Check whether it names the synthetic_vault_draft_contract lib test | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ar.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-c9.5.1.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.2/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dw.5.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-os.land/README.md

<!-- sase:referenced-by:end -->
