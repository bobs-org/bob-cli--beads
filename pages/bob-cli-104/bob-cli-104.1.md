# Bead: bob-cli-104.1 — Isolate bob-plugins docs-check from the caller's cargo target and from concurrent runs

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.1` · **Size:** small
**Created:** 2026-12-16 09:14:40 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

docs-check-isolation: give the managed bob-cli cache clone its own per-run CARGO_TARGET_DIR and serialize or isolate its docs output, fixing bob-cli-wx and bob-cli-zw in bob-plugins scripts/docs-check.sh.

## Dependencies

- **Blocks:** [bob-cli-104.2](bob-cli-104.2.md) ◐ · ⧖ 2026-12-16
