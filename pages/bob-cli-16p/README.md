# Bead: bob-cli-16p — Record Card shows number codes for areas but ignores them when typed

[Bead Pages](../README.md) / bob-cli-16p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15o.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 08:32:33 EST

## Description

On the Record Card, an `area` row and its picker show number codes, but typing one does nothing. `recordDigit` (`242r-plugin-record-card-typed-stages.js`) returns unless `recordCardPicksByCode` (`242n-plugin-record-card-model.js`) accepts the target, and that takes only choices and `root` fields. `recordCardAreaChoices` (`242x-plugin-record-card-area-rules.js`) also numbers areas `1`, `2`, ... `10` without padding, so codes would be ambiguous past nine areas.

`root` rows already do this correctly since bob-plugins 100d55cd: let `recordCardPicksByCode` accept `area` and pad the codes as `recordCardRootChoices` does. Test with more than nine areas.

Found by bob-cli-15o.1.3 (note #1), which left `area` alone because that phase had to keep the card unchanged with an older bob. It predates the epic.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/242n-plugin-record-card-model.js recordCardPicksByCode`

Open a podcasts record's card, select the Area row, and type the number shown beside an area: nothing is picked.

Area cannot be set by code on podcasts and quotes records, though the card shows codes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16p: Record Card shows number codes for areas but ignores them when typed [open]"]
```
