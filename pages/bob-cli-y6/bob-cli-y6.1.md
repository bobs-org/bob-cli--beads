# Bead: bob-cli-y6.1 — Stop Task Split and promote leaking inline fields

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.1` · **Size:** small
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-14 21:13:36 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

split-leak: fix READY bug bob-cli-xy in the Rust and JS Task Split twins and the promote path so inline fields never reach a new task's title, block ID, or alias, with shared vectors that already include the new companion keys.

## Notes

[2026-12-15T02:13:09Z · bob-cli-y6.1] PROPOSED FOLLOW-UP: Task Split cannot carry a note-stamped requirement by Close Card row key — pre-existing: plan.rs/259-task-split-req-carry.js match ReqKey against req_row_key(strip_note_stamp(node.text)) while task_complete/req_close.rs keys rows by raw node.text, so a req like "- [ ] *2026-12-13 15:02* — Docs cover every flag" returns split_stale_ref (confirmed with a throwaway carry(ReqRef::RowKey) probe on this branch; split-leak preserved that key text unchanged). Fix: hash node.text in ReqCandidate::key_text and the JS keyText twin, after checking which key the Close Card carry button actually sends.

[2026-12-15T02:13:36Z · bob-cli-y6.1] split-leak done. bob-cli: src/native/task_split/plan.rs adds SPLIT_INLINE_FIELD_RE and clean_split_title (inline fields, then trailing ^anchor, then note stamp) for candidate titles, validation, req titles, and anchor detection; carry.rs keeps the req row-key text in ReqCandidate::key_text so Close Card keys still resolve. Vectors SP62-SP69 added to tests/fixtures/task_split/vectors.json (README and docs/task-split.md section 2 and SP index updated). bob-plugins: JS twin in 256/257/259 task-split fragments, vectors copied byte for byte (cmp verified), the old JS fails SP62, and promote (task-status-cycler 030-task-toggles.js) cuts a strict [created::YYYY-MM-DDTHH:MM] value to its date with cursor edits, keeps a strict date, and leaves other values alone. Verified: cargo task_split tests (13 including the 69 vectors), just test, just lint (exit 0; plan.rs warnings also on the base tree), just fmt, just docs-check, npm test (12180 unit + 48 perf, 0 fail), bob plugins sync deployed nav-hotkeys and task-status-cycler after fast-forwarding to origin/master 875e7bc. Closed bob-cli-xy.

## Dependencies

- **Blocks:** [bob-cli-y6.11](bob-cli-y6.11.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y6.9](bob-cli-y6.9.md) ◐ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.1/README.md) | [bob-cli-y6.1](bob-cli-y6.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1e287d8`](https://github.com/bobs-org/bob-cli/commit/1e287d8fc9514125b787b85603621ed9ace500de) | fix(split): keep inline fields out of a split task's title, ID, and alias | [bob-cli-y6.1](bob-cli-y6.1.md) | 2026-12-14 21:14:48 EST |
| bob-plugins | [`bob-plugins@ce97dbf`](https://github.com/bobs-org/bob-plugins/commit/ce97dbf9cb11e96001da2c751dd6f6fe70c79053) | fix(split): keep inline fields out of split tasks and normalize promoted datetimes | [bob-cli-y6.1](bob-cli-y6.1.md) | 2026-12-14 21:15:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.1/README.md

<!-- sase:referenced-by:end -->
