# Bead: bob-cli-s9.14.1.6 — Coalesce refresh work during vault write bursts

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.6` · **Size:** medium
**Created:** 2026-12-01 16:48:41 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

## Description

burst-refresh: add a bounded per-vault burst coordinator for expensive ledger refresh lanes, keeping invalidation immediate and isolated edits and explicit gestures responsive.

## Dependencies

- **Depends on:** [bob-cli-s9.14.1.5](bob-cli-s9.14.1.5.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.14.1.7](bob-cli-s9.14.1.7.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.6.md) | [bob-cli-s9.14.1.6](bob-cli-s9.14.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ad97cd1`](https://github.com/bobs-org/bob-plugins/commit/ad97cd12f8753b9551c9d44e27182dc342082613) | perf(ledger-tools): coalesce refresh work during vault write bursts | [bob-cli-s9.14.1.6](bob-cli-s9.14.1.6.md) | 2026-12-02 01:36:27 EST |
