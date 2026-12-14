# Bead: bob-cli-xs.2 — One guarded envelope that updates several records

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.2` · **Size:** medium
**Created:** 2026-12-13 18:15:10 EST · **Closed:** 2026-12-13 19:10:34 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

record_batch: let `bob records update -i` change several records of one album in a single guarded transaction with exact inverse ops, leaving every single-record caller unchanged.

## Notes

[2026-12-14T00:10:23Z · bob-cli-xs.2] PROPOSED FOLLOW-UP: Single-record `bob records update -i` returns inverse_ops that bob then refuses when the earlier value was an empty string (envelope_empty_value) or a value the schema no longer accepts (record_invalid_value). Reproduced on the unmodified installed build. Left alone because this phase pins single-record bytes; the batch form `inverse` handles both. Record Card undo stops hitting it once record_beats sends batch envelopes.

[2026-12-14T00:10:29Z · bob-cli-xs.2] For prose_rules: the batch executor is src/native/records/update_batch.rs. Batch::run goes resolve, refuse_stale, plan_note per record, plan_album, commit. Final-state validation fits between plan_note and plan_album, where every edited note has its planned markdown. `inverse` is built from each record inverse_ops, so order.move must contribute a field.set/unset of `order` for every record it renumbers. error.stem already names the refused record; add `affected` beside it. An `inverse` replay is an ordinary envelope, so decide whether undo of a repair is exempt from the refusals. docs/reference/json-outputs.md sits at its 6000-word cap: trim when adding.

[2026-12-14T00:10:34Z · bob-cli-xs.2] Landed the batch form of `bob records update -i`: expect_records, per-op stem, optional STEM, records[], one exact `inverse`, all-or-nothing write, record_batch_v1 in albums list/check/sync. Deviation from the plan text: top-level `consequence` describes the whole envelope, and each records[] row has its own. Addition: `inverse` carries a bob-written `restore` block only when plain ops cannot rebuild the original frontmatter bytes. Verified: just check, docs-gen and docs-check pass. Single-record goldens were recorded from the unmodified source and match byte for byte. Tests cover one stale record among many, duplicate field per record, a record from another album, missing STEM, exact inverse with comments/quoting/key order under LF and CRLF, injected install failure at every file, and 75 records. Scratch copy of the live vault (optimized build, 12 runs): a batch write took p50 221 ms for 1 record, 230 ms for 5, 271 ms for 75 (slowest 326 ms); undo of 75 took p50 263 ms and left zero files different. Single form p50 377 ms on both the installed and new builds, identical response bytes. albums list JSON differs only by the new capability (68969 to 68987 bytes).

## Dependencies

- **Blocks:** [bob-cli-xs.3](bob-cli-xs.3.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.2/README.md) | [bob-cli-xs.2](bob-cli-xs.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cbb309e`](https://github.com/bobs-org/bob-cli/commit/cbb309e5ebd2b60753b3da38d350635709c97111) | feat(records): update several records in one guarded envelope | [bob-cli-xs.2](bob-cli-xs.2.md) | 2026-12-13 19:11:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | Collect measured budgets and follow-ups for the hand-off | 1 |
| read-by | [agent:bob-cli-xs.2][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-xs.3][3] | See what landed in phase 2 | 1 |
| read-by | [agent:bob-cli-xs.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][5] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
