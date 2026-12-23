# Bead: bob-cli-14s — Restore word-budget headroom in bob-cli docs/reference/configuration.md

[Bead Pages](../README.md) / bob-cli-14s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 12:41:34 EST

## Description

Proposed by bob-cli-13r.1.4 (note 2), triaged by the bob-cli-13r.1 land agent. The notes.servers section from 0fc71094 took the page to 6,007 of 6,000 words and failed docs-check on master. bob-cli-13r.1.4 trimmed one repeated sentence, which only just passes. Move a section's detail to its own page, or tighten several, and leave a few hundred words free. bob-cli-zb, bob-cli-wt and bob-cli-x4 are the same problem in other repos.

---

\## Bug

- **Location:** `docs/reference/configuration.md; budget in tools/docs/bob_docs/lint.py PAGE_BUDGETS`

Add one ordinary config key section to docs/reference/configuration.md and run just docs-check.

Unrelated changes that document a config key fail CI.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14s: Restore word-budget headroom in bob-cli docs/reference/configuration.md [open]"]
```
