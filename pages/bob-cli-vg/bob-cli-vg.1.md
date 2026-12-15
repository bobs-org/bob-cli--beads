# Bead: bob-cli-vg.1 — Shared residence rule in the Rust task-move engine

[Bead Pages](../README.md) / [bob-cli-vg](README.md) / bob-cli-vg.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8b.plan` · **Assignee:** `bob-cli-vg.1` · **Size:** medium
**Created:** 2026-12-06 21:46:06 EST · **Closed:** 2026-12-06 23:19:02 EST
**Plan:** [202612/ref\_reparent\_residence\_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)

## Description

residence-rule: add a pure Rust residence rule that updates a moved reading task's reference note `parent:` and managed embed inside `plan_task_move`, report `ref_parents[]`, and publish the cross-language golden-vector fixture.

## Notes

[2026-12-07T04:18:49Z · bob-cli-vg.1] PROPOSED FOLLOW-UP: just docs-check fails on the clean base tree (docs/reference/plugins/bob-ledger-tools.md over the 6000-word reference budget at 6002 words); unrelated to this phase, needs a docs-owner trim

[2026-12-07T04:19:02Z · bob-cli-vg.1] Residence rule landed: plan_task_move rewrites reference parent:+embed in the same write batch, reports ref_parents[] (human 📖 line + JSON) in task-move and capture transfer outputs, publishes 21-case golden vectors consumed byte-for-byte by Rust tests. Verified: 6 ref_residence + 5 task_move plan tests, full lib 9155 pass, lint/fmt clean, scratch-vault E2E (one commit, ref list shows parent sase_blog with zero diagnostics). docs-check fails identically on clean base (pre-existing ledger-tools word budget), recorded as follow-up.

## Dependencies

- **Blocks:** [bob-cli-vg.2](bob-cli-vg.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vg.5](bob-cli-vg.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.1/README.md) | [bob-cli-vg.1](bob-cli-vg.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3fb7344`](https://github.com/bobs-org/bob-cli/commit/3fb73444ffa1487316878d8513247c214aca216b) | feat(task-move): moved reading tasks drag their reference note along | [bob-cli-vg.1](bob-cli-vg.1.md) | 2026-12-06 23:20:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.1][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-vg.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->
