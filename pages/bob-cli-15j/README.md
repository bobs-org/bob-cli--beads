# Bead: bob-cli-15j — Wait for the machine menu to clear after Undo in SaseMachineHostedTests

[Bead Pages](../README.md) / bob-cli-15j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12c.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12c.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 20:31:42 EST

## Description

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/SaseMachineHostedTests.swift::testAgentTagChainsIntoTheMenuAsSeparateUndoSteps`
- **Repro:** `swift test --filter SaseMachineHostedTests.testAgentTagChainsIntoTheMenuAsSeparateUndoSteps`

Proposed by bob-cli-12c.1.2 note 3. On 2026-12-22 two Mac builds ran side by side for 70 seconds at load average about 20. This failed 16/78 on base 5165cc58 and 13/81 with Go To, always at line 139 with completionResponse still present after the first undo. Unloaded serial rate unknown. The method remains unchanged at dac3d8a3. sync triggers analysis but settle at lines 560-562 only sleeps 300 ms. Wait with a bound for the undo draft analysis and cleared menu before checking it. Keep the assertions for two separate undo steps, no rechaining, and no writes. Verify on the Mac under load.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15j: Wait for the machine menu to clear after Undo in SaseMachineHostedTests [open]"]
```
