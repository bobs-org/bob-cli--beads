# Bead: bob-cli-135 — Bob capture JSON: send the machine hue in dry runs and report a partly typed machine name as unfinished

[Bead Pages](../README.md) / bob-cli-135

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.land/README.md) · **Size:** small
**Created:** 2026-12-22 11:45:57 EST

## Description

Proposed by `bob-cli-122.10` (notes 3 and 5); triaged by the bob-cli-122 land agent.

Two small gaps in Bob's capture JSON make Mac Capture's machine preview less steady than
it could be. Neither changes what gets written.

1. **Dry run has no machine hue.** `bob capture --dry-run -f json` names `machine` and
   `existing_sase_block.machine` but not their configured color. Mac Capture reuses hues
   it saw earlier in the session (`SaseMachinePreviewLine.hue`) and shows a neutral dot
   for `stays on ● apollo` when it has seen none.
2. **A partly typed name reads as an error.** With athena and apollo configured,
   `%sase:a` parses with `needs: []` and an `unknown_sase_machine` error, so the client
   dry-runs it and shows a failed preview while the MACHINE menu is still filtering. The
   open `^` picker avoids this by reporting a need.

Suggested shape: add an additive hue beside each machine name in the dry run, and report
an additive need (mode `incomplete`) when the glued word is a proper prefix of a
configured name and nothing follows it. `bob capture` must still refuse the partial name.
Then read both in bob-mac-capture, refresh `Tests/Fixtures/sase-machine`, and cover
`%sase:a` in `SaseMachineHostedTests`.

---

\## Feature proposal

Bob reports each machine's hue in capture dry runs and a need for a partly typed machine name, and Mac Capture reads both.

The bob-cli-122 plan is met without it: names, routing and writes are right. It is cosmetic and spans two repositories with a macOS CI run.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-135: Bob capture JSON: send the machine hue in dry runs and report a partly typed machine name as unfinished [open]"]
```
