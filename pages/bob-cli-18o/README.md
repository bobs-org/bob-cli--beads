# Bead: bob-cli-18o — Suggested block IDs split words at accented letters (Répare gives ^r-pare)

[Bead Pages](../README.md) / bob-cli-18o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-183.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 06:33:39 EST

## Description

Bob's suggested block IDs drop accented letters instead of folding them, so a word is cut in two. `Répare la porte` suggests `r-pare-la` and `r-pare`, not `repare-la-porte` or `repare`.

Proposed by `bob-cli-183.1.4` (note #3) and reproduced by the `bob-cli-183.1` land agent on `735ed67b8`. It is older than that epic, but the epic's card in Mac Capture fills in the first suggestion, so it is easier to accept by accident now.

Fix: fold letters to ASCII before the words are split, in the helper that `suggest_ids_with_used` calls (`raw_words` in `src/native/capture_block_ids.rs`). Bob Navigation Hotkeys mints IDs with its own copy in `082-blocks-mint.js`, so check whether both need the change. Mac Capture sends decomposed text (`bob-cli-12m`), so test composed and decomposed input.

---

\## Bug

- **Location:** `src/native/capture_block_ids.rs raw_words`

bob capture -d -f json -- '@work Répare la porte %o:agent' lists agent_handoff.needs[0].suggestions = [r-pare-la, r-pare]

Task IDs with accented words are hard to read and to type.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18o: Suggested block IDs split words at accented letters (Répare gives ^r-pare) [open]"]
```
