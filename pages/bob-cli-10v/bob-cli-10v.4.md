# Bead: bob-cli-10v.4 — Add automatic area walks, slice reports, CLI filters, and currency probes

[Bead Pages](../README.md) / [bob-cli-10v](README.md) / bob-cli-10v.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9r.plan.md) · **Assignee:** `bob-cli-10v.4` · **Size:** medium
**Created:** 2026-12-18 16:14:05 EST · **Closed:** 2026-12-19 01:42:57 EST
**Plan:** [202612/choice\_field\_rules\_and\_root\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/choice_field_rules_and_root_albums.md)

## Description

root-albums-walk-slices-and-probes: support walk_by: false and AreaGraph default walks, per-area JSON slices, Root CLI grouping with --area, capabilities, and bob-host-currency probes.

## Notes

[2026-12-19T06:42:50Z · bob-cli-10v.4] PROPOSED FOLLOW-UP: Resolve pre-existing bob bank flag test, catalog, runner, and docs failures from e66c7791 on base 9893b7d5 (tracked by bob-cli-10y.2 / bob-cli-10y.5) — 3 native::bank::flag::tests, native::catalog::tests::public_leaves_are_entries_or_excluded (["bank", "flag"]), runner::tests::every_native_command_is_on_exactly_one_canonical_path (131 vs 130), docs_reference on bank.md/index.md, and docs-check URL src/native/bank/cli.rs:241 (docs/tasks.md)

[2026-12-19T06:42:57Z · bob-cli-10v.4] Verified walk_by: false, AreaGraph pre-order walk, root catalog guards, slices JSON + capabilities, Root CLI group + -a/--area completion, docs/reference/cli/albums.md, and bob-host-currency probes. Post-final-edit verification: cargo fmt & clippy passed; cargo test --lib native::albums 369/369 passed; targeted CLI albums/completion::vault/records::root_album 156/156 passed; workspace suite passed except 6 pre-existing e66c7791/bob-cli-10y.2 failures on base 9893b7d5 (docs_reference on albums.md passed, bank.md/index.md pre-existing); all check-scripts checks passed (test_bob_host_currency 12/12, install_ui 152/152, bench_scans 9/9, bench_capture 9/9, build_version 20/20, macos_ci_check 43/43, reconcile_drift 15/15, install_migration, note_snapshot_corpus_gate_test, capture_related_calibrate_test, highlights_coordination_acceptance 13/13, ref_agent_acceptance 5/5); smoke-tested choice-field-rules and root-albums probes against built bob binary; bob-docs check lint/drift/strict zensical build passed (only pre-existing src/native/bank/cli.rs:241 URL check failed).

## Dependencies

- **Depends on:** [bob-cli-10v.3](bob-cli-10v.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10v.5](bob-cli-10v.5.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10v.7](bob-cli-10v.7.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10v.8](bob-cli-10v.8.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10v.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10v.4/README.md) | [bob-cli-10v.4](bob-cli-10v.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0a0445e`](https://github.com/bobs-org/bob-cli/commit/0a0445e6ebf91e3af3d3deeed66a87c6a61cfa06) | feat(albums): add automatic area walks, slice reports, filters, and currency probes | [bob-cli-10v.4](bob-cli-10v.4.md) | 2026-12-19 01:44:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10v.4][1] | Verify acceptance checklist and any notes before running full checks | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10v.4/README.md

<!-- sase:referenced-by:end -->
