# Bead: bob-cli-91 — Prepared completion rejects Rust bob-cli checks for missing Python verification stages

[Bead Pages](../README.md) / bob-cli-91

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-8y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8y.land.md) · **Size:** large
**Created:** 2026-10-17 22:32:16 EDT · **Closed:** 2026-10-26 15:33:01 EDT

## Description

\## Bug

- **Location:** `bob-cli justfile check recipe and SASE prepared host-completion verification-stage mapping`

Proposer bob-cli-8y.2 note #3 reports prepared completion recovering with missing_required_stage:formatting and 14 similar project failures. Current 99b2ac4 confirms just check runs cargo fmt --check, cargo clippy --all-targets --all-features, and cargo test --no-fail-fast, emits no CHECK_STAGES, and sase tool list reports no named tools. Reproduce a prepared just check completion on this Rust project and inspect the required stages before changing policy; do not equate absent ruff/mypy stages with failed Rust work.

Passing Rust work repeatedly launches recovery agents instead of completing. Add an appropriate project check catalog or Rust-native stage mapping while preserving real formatting/lint/test obligations. Large because the correct shared-tool versus project configuration boundary needs planning. The landing audit confirmed the recipe/catalog mismatch but did not itself rerun prepared host completion.

## Notes

[2026-10-23T21:19:27Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): the symptom changed. sase 321d881250 (sase-1n8.2) now refuses sase final prepare unless the check command matches a named check tool with stages: run_silent, so the recovery-agent loop should no longer occur. bob-cli still declares no such tool (sase tool list shows none), so prepared completion remains unusable here. Remaining scope: declare a run_silent check tool for bob-cli.

[2026-10-26T19:33:01Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land] Resolved by batch-14 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.3 (bob-cli d7b87d41): sase/sase.yml declares tools.check (argv [just, check], stages: run_silent, args: deny, config inputs and just/cargo/rustc fingerprints). Fmt, clippy, and tests remain real obligations; no Python stages mapped. Lander verification: sase tool list shows check (class short); sase tool run check on the landing tree ran the full gate and succeeded (run c8a9e0b4dcd27a6e179b22b57961c99b, 153 s, exit 0), and an earlier run on the pre-fix tree failed exactly as just check did (run 4ab670b3, exit 101 on the --lib test the lander then fixed). Phase verified prepare resolves [just, check] to run_silent so prepared completion accepts it.

## References

- [bead:bob-cli-8y.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8y/bob-cli-8y.2.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-91: Prepared completion rejects Rust bob-cli checks for missing Python verification stages [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.3][1] | check tool task context for phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][2] | Need target task scope and status for landing closeout | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][3] | Need the scope for the batch-14 check-tool phase | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
