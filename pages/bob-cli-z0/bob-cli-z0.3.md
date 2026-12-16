# Bead: bob-cli-z0.3 — A second same-day print never silently replaces a queued PDF

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.3` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 12:01:59 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

queued_names: implement and close bead bob-cli-y5 using the report's choice. Snapshot prints reserve the next __vN name under the intake allocator lock, and an explicit `ref create -f` replacement says so in its output.

## Notes

[2026-12-15T17:01:45Z · bob-cli-z0.3] PROPOSED FOLLOW-UP: Same-stem notes in different folders cannot reread their _N copy the same day — found by reading the code, not reproduced. If note A already printed notes_YYMMDD and note B printed notes_YYMMDD_2, then once B's copy is filed, a second B snapshot that day refuses "already captured" instead of reading it again as notes_YYMMDD_2__v2. recapture::preflight_for_stem probes only the unsuffixed dated stem, and plan_default_target refuses a filed same-reference _N occupant. The queued case is covered by this phase: the reserve path roots the family at the planned _N target.

[2026-12-15T17:01:59Z · bob-cli-z0.3] queued_names done; bob-cli-y5 closed. Reproduced y5 first on the clean tree: a second same-day bob prose snapshot -w with intake off left one PDF in xlib, the scan filed 1, and ref create -f said nothing. Change: snapshot prints call create_vault_note_route_with_outcome with QueuedNames::Reserve. When target planning would replace a queued PDF of the same reference (new TargetPlan.replaces_queued), recapture::queued_reread roots a queued-only family at that PDF and allocates the next free <stem>__vN (skipping queued, filed, and lib names), and plan_reread_target stamps it as id. A per-stem names lock (highlights_ref/queued_names.rs; machine-local state ref/names/<sha>.lock; waits 300 s, then name_busy) is held from naming until the route returns, for both policies, skipped for -d and -o. The CLI vault-note route keeps QueuedNames::Replace, and every route that replaces a queued PDF prints 'replaced queued <path>' ('would replace queued <path>' in dry runs). Drain order: intake::enumerate_queue sorts by birth::queue_order_key, so <base>__vN files after <base> and after lower readings (__v10 after __v9), and birth lineage links them. FOR z0.7/z0.8: the generalized reading-copy and keep paths must pass QueuedNames::Reserve. Verified: just check is green after one fix to my own unit test's message assertion: fmt and clippy clean, lib 9905 tests, cli 5099/5099, all other binaries ok. just docs-gen leaves no diff; just docs-check passed. New tests: 4 CLI tests in tests/cli/prose_snapshot.rs (the concurrency test fails with the lock disabled), plus unit tests queued_names::one_stem_is_named_by_one_print_at_a_time and birth::queued_rereads_file_after_every_lower_reading. Existing prose goldens unchanged, including the at-most-one-index-build test. Budget: the default path adds one flock. The reserve path, taken only when a same-day queued copy exists, adds two DefaultTargetOccupancy builds; a Python proxy reading all 1568 live ref notes takes ~21 ms per walk, so roughly +40 ms. Docs: docs/highlights-create.md (Vault note targets, Dedupe, Recapture), docs/prose.md (Snapshots), and the ref create Recapture help.

## Dependencies

- **Depends on:** [bob-cli-z0.1](bob-cli-z0.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.8](bob-cli-z0.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md) | [bob-cli-z0.3](bob-cli-z0.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5b33adc`](https://github.com/bobs-org/bob-cli/commit/5b33adc464dcc2d62359a79ef85913ef9989b674) | fix(ref): never silently replace a queued same-day snapshot PDF | [bob-cli-z0.3](bob-cli-z0.3.md) | 2026-12-15 12:03:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.16][1] | Collect closing-note measurements and verification for the finish budget table | 2 |
| read-by | [agent:bob-cli-z0.2][2] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.3][3] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.7][4] | Learn what earlier phases built for reading_copy | 1 |
| read-by | [agent:bob-cli-z0.8][5] | Check how earlier phases measured source-set capture timing against keep budgets | 1 |
| read-by | [agent:bob-cli-z0.land][6] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->
