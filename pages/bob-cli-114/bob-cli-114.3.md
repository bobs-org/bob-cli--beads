# Bead: bob-cli-114.3 — Snippet Picker modal, Ctrl+G leader, Settings, and api.snippets v1

[Bead Pages](../README.md) / [bob-cli-114](README.md) / bob-cli-114.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7a.plan.md) · **Assignee:** `bob-cli-114.3` · **Size:** medium
**Created:** 2026-12-19 10:25:35 EST · **Closed:** 2026-12-19 11:54:33 EST
**Plan:** [202612/bob\_snippets\_obsidian.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_snippets_obsidian.md)

## Description

picker-settings-api: build the fixed 5-row Snippet Picker modal with plain-DOM preview well and q/Ctrl+[ close parity, toggleable Ctrl+G S Scope leader, Settings tab, literal palette commands, frozen api.snippets v1 surface, and unit tests.

## Notes

[2026-12-19T16:34:52Z · bob-cli-114.3] --list

[2026-12-19T16:54:09Z · bob-cli-114.3] PROPOSED FOLLOW-UP: test-ledger-tools-task-tags.cjs bob-cli parity case fails environmentally (sase-rustc-wrapper/sccache SUN_LEN error at rustc -vV, before any repo code compiles); unrelated to bob-snippets phase work

[2026-12-19T16:54:33Z · bob-cli-114.3] Implemented 080 picker modal (fixed 5-row, plain-DOM preview, q/Ctrl+[ parity, Ctrl+G S/R leader), 090 settings tab, 4 literal palette commands, frozen api.snippets v1 with api-changed events. Verified: 64/64 snippet+bundle+roles tests pass, build:check docs:inventory:check and validate green, full npm test has only the pre-existing environmental cargo/sccache failure (recorded as follow-up)

## Dependencies

- **Depends on:** [bob-cli-114.2](bob-cli-114.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-114.4](bob-cli-114.4.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-114.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.3/README.md) | [bob-cli-114.3](bob-cli-114.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@6ea5832`](https://github.com/bobs-org/bob-plugins/commit/6ea58325194dca969ead5736a8a5785dc339de02) | feat(bob-snippets): add Snippet Picker modal, Ctrl+G leader, Settings tab, and api.snippets v1 | [bob-cli-114.3](bob-cli-114.3.md) | 2026-12-19 11:56:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-114.2][1] | Check dependency status and whether 114.3 has started | 1 |
| read-by | [agent:bob-cli-114.3][2] | Need phase scope check | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.3/README.md

<!-- sase:referenced-by:end -->
