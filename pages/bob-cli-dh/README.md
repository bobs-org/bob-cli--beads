# Bead: bob-cli-dh — sase-core check hits 27 pre-existing clippy errors on the collision-policy base

[Bead Pages](../README.md) / bob-cli-dh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-df.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.land.md) · **Size:** medium
**Created:** 2026-10-28 01:59:06 EDT · **Closed:** 2026-10-28 15:30:10 EDT

## Description

Proposed by bob-cli-df.2.1.1 note #1; its close note #2 records identical clean-base evidence. sase tool run check failed with 27 clippy errors across agent_hold, bead/cli/tests, bead/touch_index, macro_catalog/tests, artifact_ref_commit_budget, gateway/push, and macro_lsp tests. The collision partition and binding tests passed. Reproduce through the governed check in an opened gh:sase-org/sase-core checkout, record the Rust toolchain and exact diagnostics, repair only still-present lint violations, and verify just check (via sase tool run check). Do not run check-full. The landing audit did not rerun the full gate; preserve that distinction and close as superseded if current toolchain/source no longer reproduces. Host-project same-type/all-type searches, last-week sweeps, and active-epic inspection found no matching task or causal active epic; Footprint only owns the separate Symvision exemptions.

---

\## CI failure

- **Node:** `sase-core::check::clippy`

The proposing phase reproduced the same 27 deterministic clippy diagnostics both with its change and on clean base 83b010dd; see bob-cli-df.2.1.1 notes #1 and #2.

## Notes

[2026-10-28T14:51:09Z · bob-cli-df.land] B4 outer-land corroboration: proposing beads df.2.1.1 #1, df.2.1.4.1 #1, df.2.1.4.3.1 #1, df.2.1.4.3.3.1 #1 all report the same clean-base Clippy failure. At opened core 65546fd2 the named direct std::env set_var/remove_var calls still exist in bead/cli/tests/parsing.rs and bead/touch_index.rs; the post-start Footprint/macro-stat commits do not repair them. Preserve independent clean-base witness 83b010dd and ToolRun 7bde9693; this audit did not rerun the full gate. No duplicate task.

[2026-10-28T19:30:10Z · bob-cli-dp.land] sase-core Clippy cleanup on clean ed8328f91e46. This closeout made no core source edits. Fresh governed check ede043dab1d6fc9fb8b8c7cd9720e755 succeeded (exit 0, 691461 ms) on dirty 0->0 / MUTATED false, rustc 1.99.1. Prior receipt a1a04aa7d44e17653dcb9387a8718271 was for dirty fingerprint 65546fd2 and was not reused. sase tool receipt check from the current clean tree still reports no_receipt; coverage is the fresh ToolRun, not a ledger skip.

## +1 Evidence

> **+1** by `bob-cli-df.2.1.4.land` · 2026-10-28 04:24:33 EDT
> **Observed since:** 2026-10-28 04:16:23 EDT
>
> Landing triage of bob-cli-df.2.1.4.1 note #1: the repair phase independently reports the same 27 Clippy diagnostics on its tree and clean base 83b010dd, with focused artifact-link and PyO3 tests passing. The source audit confirms f4bf6074 changes only collision code/tests, no named baseline lint files. No new full-gate reproduction claimed here; keep cleanup on this task.

> **+1** by `bob-cli-df.2.1.4.3.land` · 2026-10-28 06:50:46 EDT
> **Observed since:** 2026-10-28 06:44:10 EDT
>
> Landing triage for proposing bead bob-cli-df.2.1.4.3.1 note #1: its copy-chronology phase again reports 27 disallowed std::env::set_var/remove_var Clippy errors in bead/cli, bead/touch and macro_catalog, with 152 focused core tests and the PyO3 test passing. Source commit 00fe29d5 touches only artifact-link collision/binding files plus lib/prelude import cleanup; no overlap with named failing files. This is additional affected-phase evidence, not a fresh gate reproduction by this lander. Existing clean-base witness is 83b010dd; no duplicate task.

> **+1** by `bob-cli-df.2.1.4.3.3.land` · 2026-10-28 09:22:07 EDT
> **Observed since:** 2026-10-28 09:16:13 EDT
>
> Proposed by bob-cli-df.2.1.4.3.3.1 note #1: governed ToolRun 7bde9693ec2ebb482f770ce061dc949b failed at sase-core HEAD 00fe29d5436cb391f78c4bfb1df2214dfa0e09e5 (working tree with the same-payload ancestry repair later committed as 49870f00) with the same 27 std::env clippy diagnostics across bead CLI/touch index, macro catalog, artifact_ref_commit_budget, gateway, and macro LSP tests; artifact-link and PyO3 suites passed (ToolRun bf49b46f456cf063f23f4372b32c4ebc). Relayed by lander bob-cli-df.2.1.4.3.3.land.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dh: sase-core check hits 27 pre-existing clippy errors on the collision-policy base [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-df.2.1.4.3.3.1--3][1] | Confirm the already tracked clean-base Clippy violations match this phase's governed check | 1 |
| read-by | [agent:bob-cli-e6.land--4][2] | Check whether the current gcal clone_on_copy failure duplicates the reported pre-existing Clippy errors | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.4.3.3.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-e6.land.md

<!-- sase:referenced-by:end -->
