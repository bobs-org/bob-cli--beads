# Bead: bob-cli-14b — Make Swift format lint reject new style violations in Mac Capture

[Bead Pages](../README.md) / bob-cli-14b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.land/README.md) · **Size:** large
**Created:** 2026-12-23 07:30:50 EST

## Description

Proposed by bob-cli-13b.1 #1. Green master run 51054118440 logged 10,218 warnings. The probe in 51139723189 needed a non-parsing Swift file to make the lint step red. Confirmed both swift-format branches in .github/workflows/ci.yml and just format-lint omit --strict. Keep style and syntax checks consistent locally and in CI, test detection of a new violation against an unchanged baseline, preserve the bundle skip on lint failure and avoid unrelated mass formatting.

---

\## Feature proposal

Gate new style findings on changed lines or against a measured baseline, while preserving full syntax checking.

The one-Mac layout carries forward the existing checks. A new warning threshold is a separate policy decision.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14b: Make Swift format lint reject new style violations in Mac Capture [open]"]
```
