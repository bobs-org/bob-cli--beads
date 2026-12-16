# Bead: bob-cli-zr — Decide whether bob ref create -f overwrite of a vault-note snapshot keeps a version first

[Bead Pages](../README.md) / bob-cli-zr

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:20:01 EST

## Description

\## Feature proposal

Proposed by bob-cli-z0.9 (note #2), triaged by the bob-cli-z0 land agent. The keep-first hook in create_vault_note_route_with_outcome (prose and every eligible kind) runs after the `-f overwrite` branch. So `bob ref create NOTE -f overwrite` on a same-day vault-note snapshot replaces the PDF with current text and keeps no version, and its Highlights then annotate text that was never kept. Decide with Bryan whether overwrite should keep first, then implement it and update docs/highlights-create.md and docs/snapshots.md.

Changing it alters long-standing prose overwrite behavior, which the epic had to keep byte-identical, so it needs its own decision.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zr: Decide whether bob ref create -f overwrite of a vault-note snapshot keeps a version first [open]"]
```
