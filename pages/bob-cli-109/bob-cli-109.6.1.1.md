# Bead: bob-cli-109.6.1.1 — Decode Took offers and protect the capture arguments

[Bead Pages](../README.md) / [bob-cli-109.6.1](bob-cli-109.6.1.md) / bob-cli-109.6.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.md) · **Assignee:** `bob-cli-109.6.1.1` · **Size:** medium
**Created:** 2026-12-17 10:05:49 EST
**Plan:** [202612/mac\_took\_step.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_took_step.md)

## Description

protocol: record the Mac preview baseline, generate real fixtures, decode per-item offers and receipts and guard -T and ordered windows in CaptureCore. Run the shared Swift and exact-SHA gates.

## Notes

[2026-12-17T15:26:09Z · bob-cli-109.6.1.1] Mac preview baseline before Took: bob-cli 6b290975, bob-mac-capture 67e35cf0. Procedure for the panel phase: ssh mac '/usr/bin/log show --last 24h --signpost --info --predicate '\''subsystem == "org.bobs.bob-mac-capture"'\''' then Scripts/capture-perf-report --input <log> --format both preview-settled keystroke-to-paint. Opportunistic 24h dump is not an eligible-close A/B: keystroke-to-paint n=9 p50=141.27ms p95=204.28ms max=204.28ms; preview-settled n=4 p50=528.01ms p95=649.80ms max=649.80ms; extra keystrokes=36 orphan_ends=24 unpainted=27 unpaired_begins=23 unsettled=32.

[2026-12-17T15:26:26Z · bob-cli-109.6.1.1] PROPOSED FOLLOW-UP: collect a controlled eligible-close A/B Mac preview baseline in the panel phase — protocol phase cannot launch the live panel, so the opportunistic 24h signpost dump is informal only

## Dependencies

- **Blocks:** [bob-cli-109.6.1.2](bob-cli-109.6.1.2.md) ◐ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-109.6.1.3](bob-cli-109.6.1.3.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.6.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.6.1.1/README.md) | [bob-cli-109.6.1.1](bob-cli-109.6.1.1.md) | 0 |
