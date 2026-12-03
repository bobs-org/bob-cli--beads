# Bead: bob-cli-t1.15.1 — Fix t1's clippy sites, cache-sweep regressions, and the request-cache leak

[Bead Pages](../README.md) / [bob-cli-t1.15](bob-cli-t1.15.md) / bob-cli-t1.15.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Assignee:** `bob-cli-t1.15.1` · **Size:** medium
**Created:** 2026-12-03 03:54:30 EST
**Plan:** [202612/capture\_latency\_land\_repairs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md)

## Description

bob-repair: in bob-cli, fix the five clippy-gate errors t1.4/t1.6 introduced, the two cache-sweep tests t1.4 broke, and the per-thread request caches t1.5 added. Those caches outlive the capture batch and break prose extract/inline. Keep every t1 counter guard and byte-identity test green.

## Dependencies

- **Blocks:** [bob-cli-t1.15.3](bob-cli-t1.15.3.md) ◐ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.15.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.1/README.md) | [bob-cli-t1.15.1](bob-cli-t1.15.1.md) | 0 |
