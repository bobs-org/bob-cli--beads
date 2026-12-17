# Bead: bob-cli-104.2 — Fix the albums prose\_rules proptest on both saved seeds

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.2` · **Size:** medium
**Created:** 2026-12-16 09:14:40 EST · **Closed:** 2026-12-16 10:05:58 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

prose-rules-seeds: replay the HostRequired and HostInvalid seeds of an_accepted_write_breaks_nothing, root-cause the property against ProseRules::check, fix it, and commit both seeds (bob-cli-zc).

## Notes

[2026-12-16T15:05:45Z · bob-cli-104.2] bob-cli-zc: both saved seeds of albums::prose_rules::an_accepted_write_breaks_nothing now pass. Parent of this phase is 93eeda0d4. Do not close bob-cli-zc; land agent verifies.

Failing-before (93eeda0d4, both seeds in proptest-regressions/native/albums/prose_rules.txt): cargo test --lib native::albums::prose_rules::tests::an_accepted_write_breaks_nothing — panicked "d HostInvalid" at prose_rules.rs:1277 on seed cc a6e9ca559d5bd3211f5060f7316a7ab96d32f657defecd8af606cf90412f4413 (start a to_write anchor memory, d to_write fold - a, edits {0: x seed}). Seed cc d15588048ded03c04e8e13b45522473d39e52e5fcb10e60183ebd5896a280a27 is the HostRequired sibling (no-op rewrite of fold b plus placing an anchor).

Passing-after: same command, 3 consecutive default-case-count passes (2.12s, 2.12s, 2.10s). parking_an_anchor_refuses_a_fold_that_has_no_section and cli records_prose::an_anchor_never_leaves_folds_behind pass. just check passed.

Root cause: HostInvalid was a checker bug — stranded() treated a fold with no section as already apart (None != host section), so parking the host was accepted; attention then reported HostInvalid because the parked host lost its role. Fix: apart requires fold.section.is_some(), matching docs/records.md prose_anchor_has_folds. HostRequired was a property bug — touched meant "stem appears in the edit set", so a no-op rewrite counted as a touch. Checker is right (Nothing cascades). Fix: touched means role/host/section or an active status actually changed.

No epic decision branch applies to this phase (direct_cancel_notes, cancel_clears_completion, xd_mixed_line, close_stale_beads, perf_gate_retry are other phases).

[2026-12-16T15:05:58Z · bob-cli-104.2] Both zc seeds pass: HostInvalid was stranded() treating a sectionless fold as already-apart (now requires fold.section.is_some()); HostRequired was the property counting a no-op rewrite as touched (now role/host/section/active-status). Property passed 3x at default case count; just check passed. bob-cli-zc left open for the land agent.

## Dependencies

- **Depends on:** [bob-cli-104.1](bob-cli-104.1.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.3](bob-cli-104.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.2/README.md) | [bob-cli-104.2](bob-cli-104.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`af20675`](https://github.com/bobs-org/bob-cli/commit/af20675c27b0a8a8082b335fc25b9b2ff6bea48e) | fix(albums): keep prose\_rules seeds from failing an accepted write | [bob-cli-104.2](bob-cli-104.2.md) | 2026-12-16 10:07:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.2][1] | Need phase notes and remaining work from prior agents | 2 |
| read-by | [agent:bob-cli-104.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->
