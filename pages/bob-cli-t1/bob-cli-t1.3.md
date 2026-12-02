# Bead: bob-cli-t1.3 — Linearize the mention scan and scope mention mirrors to the edit

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.3` · **Size:** medium
**Created:** 2026-12-02 09:13:15 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mentions: compute per-file derivations once in task_relations/mentions.rs (comment spans, target block-ID counts, malformed Depends-On owners) and fences once per note in dependency_graph. Scan only written notes as mention sources, and skip mention mirrors when the edit provably cannot change a mention pair. Prove it with byte-identical goldens, reconcile parity, and N-vs-4N scaling guards.

## Dependencies

- **Depends on:** [bob-cli-t1.1](bob-cli-t1.1.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.5](bob-cli-t1.5.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.6](bob-cli-t1.6.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.3/README.md) | [bob-cli-t1.3](bob-cli-t1.3.md) | 0 |
