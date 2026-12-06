# Bead: bob-cli-ux.1 — Cascade and restore planner

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.1` · **Size:** medium
**Created:** 2026-12-06 09:02:25 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

planner: Build the pure Rust project_cancel module. It works out membership across the project tree, writes the cascade (status, cancelled date, Cancel Log entry, lane tail, Pomodoro link prune, recovery of outside dependents), recognizes untouched cascade entries, and plans the restore that runs on every sync pass, including re-deriving Blocked. It returns refusals with fixture tests.

## Dependencies

- **Blocks:** [bob-cli-ux.2](bob-cli-ux.2.md) ◐ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.3](bob-cli-ux.3.md) ◐ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ux.1.md) | [bob-cli-ux.1](bob-cli-ux.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cbd6817`](https://github.com/bobs-org/bob-cli/commit/cbd68179a9db663247f88efb10faf61fda5b0187) | feat(project-cancel): add cascade and restore planner | [bob-cli-ux.1](bob-cli-ux.1.md) | 2026-12-06 09:39:55 EST |
