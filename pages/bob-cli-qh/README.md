# Bead: bob-cli-qh — nav-hotkeys parent picker classifies bank\_month notes as records (missing from PARENT\_RULE\_NON\_RECORD\_TYPES)

[Bead Pages](../README.md) / bob-cli-qh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6h.final` · **Size:** small
**Created:** 2026-11-26 09:18:40 EST

## Description

bob-plugins plugins/bob-navigation-hotkeys/src/208-parent-note-picker-model.js keeps PARENT_RULE_NON_RECORD_TYPES = {article, mail, day, done, type}. Any typed note outside that set classifies as a record, and bank_month is not in the set, so bank/YYYY-MM.md notes (type: [[bank_month]]) classify as records in parentRuleKindOf. Consequence: the parent picker applies record parent rules to bank month notes (e.g. refusing non-album parents with not-record-parent), even though their canonical parent is the bank hub. First reported by the cld researcher in the bank-hub demotion swarm; lead verified the set contents on bob-plugins master (fast-forwarded 2026-11-26). Fix is likely adding bank_month to the set (and auditing 242d albumSchemaEntryKindOf for the same omission) plus a pinning test. Keep this separate from the bank.md area-type demotion epic.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/208-parent-note-picker-model.js:22-28 (PARENT_RULE_NON_RECORD_TYPES)`

Read the set at 208:22-28: bank_month is absent, so parentRuleTypeNames/parentRuleKindOf classify a type: [[bank_month]] note as a record. Exercise the parent picker on bank/2026-11.md and observe record parent rules applied.

Parent picker gestures on bank month notes get record semantics (wrong parent-kind refusals); low frequency since month-note parents are machine-written, but confusing when it fires.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qh: nav-hotkeys parent picker classifies bank_month notes as records (missing from PARENT_RULE_NON_RECORD_TYPES) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mm--code][1] | Need the candidate report before filing or corroborating | 1 |
| read-by | [agent:bob-cli-qj.2][2] | Compare the bank-month note-kind failure with the bank props contract failure for duplicate or related scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qj.2/README.md

<!-- sase:referenced-by:end -->
