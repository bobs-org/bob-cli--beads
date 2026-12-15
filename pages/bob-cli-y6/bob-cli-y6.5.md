# Bead: bob-cli-y6.5 — Instant contract, shared vectors, and Rust readers

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.5` · **Size:** large
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-14 22:13:39 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

instant-contract: write the companion storage/validity/display contract and shared vectors, add the Rust `task_instants` resolver and minute helpers, extend `tasks_suffix_start` and canonical order, and teach every Rust key list about the companions.

## Notes

[2026-12-15T03:13:15Z · bob-cli-y6.5] PROPOSED FOLLOW-UP: Book overwrite must carry a chapter created_at — highlights_ref/overwrite/book.rs::has_custom_fields treats any unknown key (so created_at) as authored, and the regenerated chapter lines would drop a companion. When rust-birth-writers stamps book births, it must teach both the classifier and the regenerator to carry a valid chapter created_at.

[2026-12-15T03:13:21Z · bob-cli-y6.5] PROPOSED FOLLOW-UP: PDF guard vs #hide placement — highlights_ref/guard.rs::without_close_date_stamp now drops one [closed_at:: …] only when it sits right before the sync-style [completion::]/[cancelled::] ahead of ^ref (as this phase specified). place_instant puts closed_at at the start of the trailing run, i.e. before a trailing #hide tag, so a Bob close on a `- [ ] #task [[lib/x.pdf]] #hide ^ref` line would read as a non-checkbox edit. rust-close-writers (bob ref checkbox flips) must either let the guard drop one valid closed_at anywhere in the run or not stamp closed_at on generated PDF ref lines.

[2026-12-15T03:13:26Z · bob-cli-y6.5] PROPOSED FOLLOW-UP: JS removal parity — TR3 requires adjacent removed fields to collapse to one space. The Rust shared collapse helper (freshness/placement.rs::remove_ranges_collapsing, also behind remove_named_field) previously left a double space for adjacent duplicates; it now leaves one, which also changes prune_unblocked/clear_keeps output for adjacent duplicate [unblocked::]/[keeps::] fields. js-instant-readers should make the JS removal helpers (and markUnblockedLine/keeps clearing, if they share one) match.

[2026-12-15T03:13:39Z · bob-cli-y6.5] Verified: just check green (fmt, clippy -D unused, 53 test binaries, 15677 passed, 0 failed); just docs-check green (449 passed, 1 skipped). tests/fixtures/task_instants/vectors.json has 76 cases (39 resolve TI1-TI39, 15 minute TM1-TM15, 17 place TP1-TP17, 5 remove TR1-TR5), all passing in Rust plus place/idempotence/remove properties. Freshness P1-P20 and UB1-UB19 pass untouched; P21-P26 and UB20 added. Four key lists fixed with tests (note_snapshot BOOKKEEPING_FIELDS, annotation strip_created_task_properties, guard without_close_date_stamp, gcal split_suffix) plus clean_description regression test; re-audit also fixed capture/dependencies.rs task_description_of. No production writer emits a companion; Cargo.toml and CHANGELOG.md untouched.

## Dependencies

- **Blocks:** [bob-cli-y6.6](bob-cli-y6.6.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y6.7](bob-cli-y6.7.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y6.9](bob-cli-y6.9.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.5.md) | [bob-cli-y6.5](bob-cli-y6.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`129c423`](https://github.com/bobs-org/bob-cli/commit/129c42320fd45d5e3bbf42dfc75348a02aed1008) | feat(tasks): add the task-instants contract, shared vectors, and Rust readers | [bob-cli-y6.5](bob-cli-y6.5.md) | 2026-12-14 22:14:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.7][1] | Need closed phase notes for instant contract details | 1 |
| read-by | [agent:bob-cli-y6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
