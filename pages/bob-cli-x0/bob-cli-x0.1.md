# Bead: bob-cli-x0.1 — bob ref rows emit parent\_chain (bob-cli)

[Bead Pages](../README.md) / [bob-cli-x0](README.md) / bob-cli-x0.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8y.plan.md) · **Assignee:** `bob-cli-x0.1` · **Size:** small
**Created:** 2026-12-11 08:07:56 EST
**Plan:** [202612/refs\_cmd\_p\_scope\_filter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md)

## Description

chain: add the additive `parent_chain` field (HomeResolver ancestry, area and project notes only, nearest first, `closed` flags, `[]` when no home) to every `bob ref list` / `find` / `show` row under schema 1, with synthetic-vault tests, a before/after bench, and docs/ref.md; `-P` keeps its direct-parent semantics.

## Dependencies

- **Blocks:** [bob-cli-x0.3](bob-cli-x0.3.md) ◐ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.1/README.md) | [bob-cli-x0.1](bob-cli-x0.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`df172de`](https://github.com/bobs-org/bob-cli/commit/df172ded7bd9fc60deafd7e86c5f83e2e88f5a2f) | feat(ref): emit parent ancestry on library rows | [bob-cli-x0.1](bob-cli-x0.1.md) | 2026-12-11 08:27:48 EST |
