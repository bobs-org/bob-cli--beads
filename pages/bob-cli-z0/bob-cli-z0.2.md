# Bead: bob-cli-z0.2 — Shared write-once version store with a legacy prose union reader

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.2` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_store: extract publish, lock, verify, damage, doctor, and Git-rule code from prose/snapshots.rs into one store module. Add the `.bob/snapshots/<route>.snap/` layout and manifest v2, and read legacy prose versions through one union reader. Prose output stays byte-identical.

## Dependencies

- **Blocks:** [bob-cli-z0.6](bob-cli-z0.6.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md) | [bob-cli-z0.2](bob-cli-z0.2.md) | 0 |
