# Bead: bob-cli-119 — SASE memory validation reports stale size-guide token counts

[Bead Pages](../README.md) / bob-cli-119

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-117.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.land/README.md) · **Size:** small
**Created:** 2026-12-20 10:33:48 EST

## Description

Open sase using /sase_repo. At e786a8d86d, run sase memory init --check --diff with the required plugins installed. It reports +2 / -2 in the generated memory README, changing the size-guide count from 642 to 643 and the total from 24832 to 24833. Commit 177b51e7e0 lengthened the xxlarge example in the size template and generated note without refreshing the index. Follow /sase_memory_write for generated memory work. Restore the generated counts using the canonical workflow and verify the check and just validate. Independent of the attachment changes.

---

\## CI failure

- **Node:** `sase::validate::init memory --check`

The same two token counts fail in the phase and in two clean landing checks, including with SASE source on PYTHONPATH. The estimate is a deterministic function of text length.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-119: SASE memory validation reports stale size-guide token counts [open]"]
```
