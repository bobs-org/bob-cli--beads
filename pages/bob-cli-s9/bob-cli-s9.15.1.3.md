# Bead: bob-cli-s9.15.1.3 — Bound requirement, drawer, anatomy, and bank marks

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.3` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

task-structure: reuse structural document facts and line indexes for requirement, drawer, anatomy, and bank renderers, preserving ownership and selection reveal.

## Notes

[2026-12-02T00:19:42Z · bob-cli-s9.15.1.3] Migrated req/drawer/anatomy/bank onto shared editor facts and 015a incremental mapping. Forests/tokens cache by document identity; anatomy skips toString on hit; drawers selectionSensitive=false (CSS .cm-active reveal); structural doc-change rebuilds currently visible lines. Rebased onto 03c68bbe (task-marks 04d79925 + daily-context 4a257f62). After rebase: typing best 11.33 median 12.76 p95 19.39 ms/op; cursor 3.78/4.34/4.85; selection-only 0.99/1.17; viewport-only 4.11/5.73; first-use 85.17 ms; coverage reqs 4, drawer 1, anatomy 5+1, bank-note 361; load 6.8/9.6/10.5; node v22.14.0 sha 03c68bbe. Focused anatomy/bank/drawer-twin/daily-context/CPU 52/52. Unit 10852/10852. validate + docs:inventory:check green. Vault sync copied bob-ledger-tools main.js from this checkout (03c68bb uncommitted). Timed 14ms loop keeps editor-core composition so ceilings stay comparable; drawer/anatomy stay in coverage/first-use/registration.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.3/README.md) | [bob-cli-s9.15.1.3](bob-cli-s9.15.1.3.md) | 0 |
