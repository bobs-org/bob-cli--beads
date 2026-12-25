# Bead: bob-cli-16u.1.4 — Let a bridge update a bead's task text

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.4` · **Size:** medium
**Created:** 2026-12-25 10:16:19 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

fields: in sase-core and sase, add a mutable mark to task-type fields that only host and bridge origins may use, and a structured answer to how far one change got.

## Notes

[2026-12-25T16:17:36Z · bob-cli-16u.1.4] PROPOSED FOLLOW-UP: `just check` in a sase-core checkout opened from a bob-cli workspace fails on code nobody changed — Clippy looks for its config in parent folders and finds bob-cli's clippy.toml, whose disallowed-methods rule bans std::env::set_var. sase-core's own tests use it (crates/sase_macro_lsp/src/catalog_cache.rs, crates/sase_core/src/macro_catalog/tests/snippets.rs). Workaround used here: CLIPPY_CONF_DIR set to an empty folder outside the workspace. A lasting fix is a clippy.toml in the sase-core root, or scripts/check.sh setting CLIPPY_CONF_DIR.

## Dependencies

- **Blocks:** [bob-cli-16u.1.8](bob-cli-16u.1.8.md) ◐ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.4/README.md) | [bob-cli-16u.1.4](bob-cli-16u.1.4.md) | 0 |
