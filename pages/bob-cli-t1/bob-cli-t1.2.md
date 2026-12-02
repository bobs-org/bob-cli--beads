# Bead: bob-cli-t1.2 — Mac keystroke signposts and the capture-perf-report script

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.2` · **Size:** small
**Created:** 2026-12-02 09:13:15 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:57b0d946e2841244cbd205f8 | attached via sase artifact create --bead |

<!-- sase:links:end -->

## Description

mac-signposts: in bob-mac-capture, add the missing signpost spans (completion per context, token-start refetch, applyParse UI, picker index, keystroke-to-paint, preview settled, first parse after submit). Check in Scripts/capture-perf-report, which turns `log show` output into p50/p95 per span, and record the existing-span baseline from the Mac.

## Dependencies

- **Blocks:** [bob-cli-t1.12](bob-cli-t1.12.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.9](bob-cli-t1.9.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.2/README.md) | [bob-cli-t1.2](bob-cli-t1.2.md) | 0 |
