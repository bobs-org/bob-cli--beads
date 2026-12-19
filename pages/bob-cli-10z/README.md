# Bead: bob-cli-10z — Refresh stale committed record fixtures in bob-mac-capture

[Bead Pages](../README.md) / bob-cli-10z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10v.land/README.md) · **Size:** small
**Created:** 2026-12-19 05:21:25 EST

## Description

Proposed by bob-cli-10v.7 (note #1, PROPOSED FOLLOW-UP) and triaged by bob-cli-10v.land. Regenerating Scripts/generate-record-fixtures.sh against current bob produces unrelated diffs on older committed record fixtures: record-capture-mixed.json task rendering gained [created_at:: ...] and category suggestion order reshuffled (Cafe/Pizza/Tacos/Thai). Re-run Scripts/generate-record-fixtures.sh fully against current bob, update any affected CaptureCoreTests expectations, and verify portable-check and macOS CI.

---

\## Bug

- **Location:** `bob-mac-capture: Tests/Fixtures/record-capture-mixed.json and Scripts/generate-record-fixtures.sh`

In bob-mac-capture, run Scripts/generate-record-fixtures.sh against current bob-cli and inspect git diff on Tests/Fixtures/record-capture-mixed.json and category suggestion fixtures.

Future fixture regenerations in bob-mac-capture carry unrelated diffs that authors have to hand-revert, masking real fixture regressions.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10z: Refresh stale committed record fixtures in bob-mac-capture [open]"]
```
