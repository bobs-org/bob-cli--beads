# Bead: bob-cli-s9.19.1 — Restore the parallel stats scan and retire the stats-facts namespace

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.1` · **Size:** medium
**Created:** 2026-12-04 04:01:46 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

## Description

stats-scan: in bob-cli, route StatsIndex::read back to the parallel read_with scan, retire the stats-facts vault-cache namespace and its docs, keep stats and periods output byte-identical, and prove warm and cold stats/periods are no slower than the pre-epic base with bench_scans.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.1/README.md) | [bob-cli-s9.19.1](bob-cli-s9.19.1.md) | 0 |
