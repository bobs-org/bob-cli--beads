# Bead: bob-cli-xt.3 — Typed settings for prose notes

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.3` · **Size:** medium
**Created:** 2026-12-13 20:24:14 EST · **Closed:** 2026-12-13 21:44:29 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

prose_props: Add the props_prose_contract_v1 settings contract (title, summary, parent, section_numbers) with prose-aware parent rules, and move those four rows of the editor coverage table from deferred to covered.

## Notes

[2026-12-14T02:44:29Z · bob-cli-xt.3] prose_props done: props_prose_contract_v1 published (title, summary, parent, section_numbers) with prose-aware parent rules (area/root, open project, or prose note; cycles refused). Editor coverage moved 4x props.prose rows Deferred->setting.set; notebook rows stay deferred. Verified: cargo test --workspace exit 0 (lib 9650 passed; cli full suite passes incl 32 props + catalog features with new capability), 4 new prose contract tests pass (capability/order/ghosts, set/clear/undo incl quoted+emoji title, parent accept/refuse, bad values), cargo fmt clean, workspace clippy gate exit 0, just docs-gen + just docs-check pass (449 passed, 1 skipped). Docs updated in docs/props.md. No memory notes edited. No epic-symbol entries.

## Dependencies

- **Blocks:** [bob-cli-xt.7](bob-cli-xt.7.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.3/README.md) | [bob-cli-xt.3](bob-cli-xt.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5d6469e`](https://github.com/bobs-org/bob-cli/commit/5d6469ee6d14275fe2018d8ab0710c0a8c9a211f) | feat(props): add prose settings contract with prose-aware parents | [bob-cli-xt.3](bob-cli-xt.3.md) | 2026-12-13 21:46:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xt.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:ir--code][2] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
