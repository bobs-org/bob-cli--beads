# Bead: bob-cli-14m — Pin the shared SASE completion fixture's hash in bob-plugins and bob-mac-capture tests

[Bead Pages](../README.md) / bob-cli-14m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 09:29:56 EST

## Description

Proposed by `bob-cli-133.1.7` (note #4), and named as a cost in `decisions:recipe-completion-has-one-contract`.

---

\## Feature proposal

Have each repository's own test suite check the sha256 of its copy of the SASE completion contract fixture: `scripts/fixtures/sase-completion-contract.json` in bob-plugins and `Tests/Fixtures/sase-completion-contract.json` in bob-mac-capture. Today both are `e5633d3e27153d32d4d3edcbdca5130fd7e04fe7ad5931c4d834d94ec0adf5e4`. The failure message should name the other repository and say to change both files together. Then a one-sided edit fails at once.


The epic promised one shared fixture and a byte comparison at acceptance, and both are done. A standing guard against later drift is new work in two repositories.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14m: Pin the shared SASE completion fixture's hash in bob-plugins and bob-mac-capture tests [open]"]
```
