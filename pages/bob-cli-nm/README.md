# Bead: bob-cli-nm — Copy chips phase 3: vault-wide snippet picker, masked copy\* chips, rich-text card copy, per-note opt-out

[Bead Pages](../README.md) / bob-cli-nm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ni.land` · **Size:** large
**Created:** 2026-11-19 14:21:13 EST

## Description

\## Feature proposal

Implement the research report's deferred phase 3 for bob-copy-chips (research:202611/obsidian_copy_chips/obsidian_copy_chips.md): (1) a vault-wide "Copy a snippet…" picker over every copy chip and bob-copy fence; (2) a masked `copy*` chip variant whose face hides the payload; (3) rich-text (HTML) copy from a bob-copy card; (4) a per-note opt-out from chip rendering. Each should reuse api.copyChips v1 (parse/scanLine/serialize/chipAt/copy) and the conformance vectors in bob-plugins scripts/fixtures/copy-chips-vectors.json. Masked chips must not claim to be a secret store (plan non-goal A8).

The copy-chips epic bob-cli-ni (plan:202611/copy_chips.md) deliberately shipped only research phases 1–2 plus vault adoption; its plan defers phase 3 and asks the adopt phase to record it as a proposed follow-up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nm: Copy chips phase 3: vault-wide snippet picker, masked copy* chips, rich-text card copy, per-note opt-out [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5k.gem][1] | Check follow-up beads from copy-chips epic for design overlap and scope | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5k.gem/README.md

<!-- sase:referenced-by:end -->
