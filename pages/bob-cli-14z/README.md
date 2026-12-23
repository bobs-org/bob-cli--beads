# Bead: bob-cli-14z — Close a question bead once Bryan answers the question himself

[Bead Pages](../README.md) / bob-cli-14z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 12:43:39 EST

## Description

Proposed by bob-cli-13r.1.15 (note 2), triaged by the bob-cli-13r.1 land agent. When the worker ended with a done return and no receipt, sase refuses to close the bead. If Bryan then writes the answer, harvest moves the agent note to Review but leaves the bead open. bob agents requests already reports the answer's digest, so harvest could record it as the receipt and close the bead. It must act only on beads whose worker has ended with a done return.

---

\## Feature proposal

sase-bob harvest records the digest bob reports as the answer receipt and closes the question bead when its worker is done and Bryan has answered.

Epic bob-cli-13r.1 only had to refuse closes without an answer; closing beads on a person's answer is new harvest behavior.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14z: Close a question bead once Bryan answers the question himself [open]"]
```
