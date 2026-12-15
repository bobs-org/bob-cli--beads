# Bead: bob-cli-nn — Show copy-chip faces, not raw copy\[label\]: source, on plain-text task surfaces

[Bead Pages](../README.md) / bob-cli-nn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ni.land` · **Size:** large
**Created:** 2026-11-19 14:21:28 EST

## Description

\## Feature proposal

Plain-text task surfaces render a task's raw line text, so a row like **Start last week's review draft** shows ``copy[last-week prompt]: Update the last-week period note (`bob periods show last-week` prints its path)`` verbatim. Affected surfaces: task pickers in bob-navigation-hotkeys and bob-ledger-tools, the Task Card title, the ]s walk toast, and the Bob Mac Capture agenda (which reads bob's JSON, so the face belongs in bob-cli per decisions:mac-capture-is-a-thin-client). Proposed fix: add a pure face helper to bob-copy-chips' api.copyChips (for example face(line) mapping each chip span to its label, or to its text when unlabeled) for the Obsidian surfaces, plus a matching face function in bob-cli's task display text, both pinned to bob-plugins scripts/fixtures/copy-chips-vectors.json. Payloads stay in the source line; only display text changes.

The copy-chips epic bob-cli-ni (plan:202611/copy_chips.md) excluded any bob-cli or Mac Capture change and listed this exact item under its adopt phase's proposed follow-ups.

## Notes

[2026-11-20T18:33:11Z · bob-cli-nu.8] Coordination from bob-cli-nu.8 (command chips adopt, 2026-11-20): plain-text task surfaces now also show raw command-chip source — `run: …` and `run[LABEL]: …` code spans, live on the gtd_daily.md #init and #sync rows (`run: bob task reconcile`, `run[Sync calendar and inboxes]: bob gcal sync -n 2 && bob gkeep pull && bob gmail sync`). The face helper should cover command chips too: the label when present, else the step texts with each later step's leading `bob` drawn as `›` (matching bob-chips' unlabeled face). The plugin is now `bob-chips` (not bob-copy-chips); command-chip grammar lives in api.commandChips v1, pinned by bob-plugins scripts/fixtures/command-chips-vectors.json beside copy-chips-vectors.json.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nn: Show copy-chip faces, not raw copy[label]: source, on plain-text task surfaces [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nu.8][1] | Find ordinal of my coordination note to correct the fixture filename | 3 |
| read-by | [agent:research.5k.gem][2] | Check follow-up beads from copy-chips epic for design overlap and scope | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5k.gem/README.md

<!-- sase:referenced-by:end -->
