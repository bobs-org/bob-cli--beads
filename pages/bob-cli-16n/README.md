# Bead: bob-cli-16n — bob capture stores a dead area link when a choice rule names an area note that is gone

[Bead Pages](../README.md) / bob-cli-16n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15o.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 08:32:14 EST

## Description

A choice rule can fill in a record's `area`. When the area note it names is gone, `bob records new` refuses the album, but `bob capture` reads that one album without the vault-wide rule checks and writes the dead link.

`refuse_unusable_rule_roots` in `src/native/records/plan.rs` already stops this for `values: root` fields, and skips every other kind. Covering `FieldKind::Area` there should fix it. Keep ordinary capture off the vault read: load the lookup only when a rule filled in the field.

Found by bob-cli-15o.1.1 (note #2) and reproduced again by the bob-cli-15o.1 land agent on 8996147f3. It predates that epic. `question` no longer has choice rules, so today only another root album with `always_sets: [area]` is exposed.

---

\## Bug

- **Location:** `src/native/records/plan.rs refuse_unusable_rule_roots`

Root album with a choice whose rules.set.area is [[gone]]; bob capture 'My clip @clips/' with the bullet '- kind:: a' writes area: "[[gone]]", while bob records new clip Other -s kind=a refuses.

A record gets a link to no area, so it counts on no Area Card.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16n: bob capture stores a dead area link when a choice rule names an area note that is gone [open]"]
```
