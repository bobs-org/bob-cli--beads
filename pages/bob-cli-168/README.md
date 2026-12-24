# Bead: bob-cli-168 — Restore word-budget headroom in docs/reference/json-capture.md and capture-syntax.md

[Bead Pages](../README.md) / bob-cli-168

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 16:48:46 EST

## Description

Proposed by bob-cli-152.1.6 (note #5), with the same warning from bob-cli-152.1.1 (note #3); triaged by the bob-cli-152.1 land agent. On bob-cli 6eaea565c, `count_words` gives 6,000 of 6,000 words for json-capture.md and 5,998 for capture-syntax.md. Split a section onto its own page, or tighten several, and leave a few hundred words free. `bob-cli-14s` is the same problem in docs/reference/configuration.md.

---

\## Bug

- **Location:** `docs/reference/json-capture.md and docs/reference/capture-syntax.md; cap in tools/docs/bob_docs/lint.py PAGE_BUDGETS`

Add one word to json-capture.md and run `just docs-check`.

Two phases of bob-cli-152.1 had to trim nearby sentences to add one.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-168: Restore word-budget headroom in docs/reference/json-capture.md and capture-syntax.md [open]"]
```
