# Bead: bob-cli-11h — Task requirement fixture copies diverge from bob-cli canonical files

[Bead Pages](../README.md) / bob-cli-11h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p9.f0--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1p9.f0.md) · **Size:** medium
**Created:** 2026-12-20 14:22:01 EST

## Description

After npm ci, npm run test:unit at bob-plugins HEAD 89167da4fa8884ddab2fb6d22ba1f5a141fa64b0 reported four failures where task requirement fixture copies differ byte-for-byte from bob-cli canonical fixtures. The failing nodes cover task_anatomy README, req-instants vectors.json, task_reqs README copies, and task-status-cycler task_reqs README. Update the affected fixture copies from the canonical source and verify the unit suite.

---

\## CI failure

- **Node:** `test-ledger-tools-task-anatomy-copies.cjs::every ledger-tools copy of task_anatomy fixtures is byte-identical; test-req-instants-twin.cjs::req-instant fixtures match bob-cli; test-task-reqs-twin-copies.cjs::every plugin copy of task_reqs fixtures is byte-identical; test-task-status-cycler-task-reqs-vectors.cjs::fixture copies match bob-cli byte for byte`

Each node uses byte-for-byte fixture comparisons, so its failure is a checked-in content mismatch rather than timing-dependent behavior.

## References

- file:explicit:44a03af06da832a3cfd44137

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11h: Task requirement fixture copies diverge from bob-cli canonical files [open]"]
```
