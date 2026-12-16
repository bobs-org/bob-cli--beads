# Bead: bob-cli-z1.1 — One semantic key text for req rows

[Bead Pages](../README.md) / [bob-cli-z1](README.md) / bob-cli-z1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.1` · **Size:** small
**Created:** 2026-12-15 13:16:31 EST · **Closed:** 2026-12-15 14:23:13 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

## Description

req-row-identity: fix the pre-existing close-card vs carry row-key mismatch with one semantic req text in Rust and the JS twins, plus RQ round-trip vectors.

## Notes

[2026-12-15T19:22:59Z · bob-cli-z1.1] PROPOSED FOLLOW-UP: flaky highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — failed once in full `just check` with name_busy ("another print of post_261213 is still running on this host") on code this phase never touches (landed with bob-cli-z0.3); passed 3/3 in isolation, so it likely races a host-global print lock under parallel test threads or concurrent agents. No task bead tracks it yet.

[2026-12-15T19:23:13Z · bob-cli-z1.1] Fixed the req row-identity mismatch: new task_reqs::req_key_text (node text, anchor already peeled, minus a canonical note-stamp lead); req_row_key derives it, so close-card keys (req_close), carry (task_split/carry, no pre-strip), the write pass (req_writes::find_pending_node) and landing (req_landing::req_line) all agree. JS twins: taskReqKeyText in the cycler RQ twin, recopied byte-for-byte to nav and Block ID Prompt and exported; nav carry keyText, cycler 198c find-pending, and 198f landing use it. Added RQ26-RQ28 (stamped incl. signed and date-colon, plain and anchored, duplicate titles one stamped) with row_keys, copied byte-for-byte into cycler/nav/block-id/ledger fixtures. New Rust req_row_identity_tests and JS test-task-reqs-row-identity.cjs round-trip every keyed row close card -> carry (library carry and plan_req_writes) with no split_stale_ref, and a one-minute owner created_at edit still refuses req_close_stale; the Rust round-trip fails on the pre-fix code with split_stale_ref. Owner preimage key unchanged. Docs: task-dependencies 12.25 row.key formula and task-requirements 6/10. Verified: cargo fmt --check, clippy (just check), cargo test all green except one unrelated flake (recorded as PROPOSED FOLLOW-UP); just docs-check; bob-plugins npm run build, npm test (12439 pass, 0 fail), docs:check; bob plugins sync up to date.

## Dependencies

- **Blocks:** [bob-cli-z1.2](bob-cli-z1.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.1/README.md) | [bob-cli-z1.1](bob-cli-z1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`93f8d2b`](https://github.com/bobs-org/bob-cli/commit/93f8d2b090915265e12a23bcaba46f40ec5507a8) | fix(reqs): key req rows by one semantic text so close card and carry agree | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:23 EST |
| bob-plugins | [`bob-plugins@dc823b0`](https://github.com/bobs-org/bob-plugins/commit/dc823b072ebb0170c3c1b9732815d6659f263f82) | fix(reqs): key req rows by one semantic text in every twin | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z1.3][2] | check notes for prior work and predecessor phase notes | 1 |
| read-by | [agent:bob-cli-z1.5][3] | Check sibling phase notes and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md

<!-- sase:referenced-by:end -->
