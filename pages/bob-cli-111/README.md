# Bead: bob-cli-111 — Adopt choice-field rules and root albums on live vault notes (sase\_blog\_zettel, question, podcasts) after host currency passes

[Bead Pages](../README.md) / bob-cli-111

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10v.land/README.md) · **Size:** large
**Created:** 2026-12-19 05:21:45 EST

## Description

Deferred post-rollout follow-up from plan:202612/choice_field_rules_and_root_albums.md (section 'Follow-Up (Post-Rollout): Host-Currency Gate & Live Vault Migrations') and triaged by bob-cli-10v.land. Once bob-cli-10v closes and its bob-cli commits + bob-ledger-tools plugin deploy have rolled out to apollo, athena, and mac, propose and run one guarded tale embedding the two migration open questions from research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md as decisions: (1) gate first with scripts/dev/bob-host-currency --probe choice-field-rules --probe root-albums --plugin bob-ledger-tools=bob-choice-rules-root-albums-v1 (must exit 0); (2) Migration A: add choice rules to ~/bob/sase_blog_zettel.md (status.to_write -> require [role], status.placed -> require [role, placement], role.fold -> require [placement]) and verify bob records check sase_blog_zettel reports 0 errors/warnings; (3) Migration B: convert ~/bob/question.md to a root album (parent: [[root]], required area: {values: area}, topic.paperclip -> set area [[dev]]) with reviewer decision on whether topic stays required with always_sets: [area] + walk_by: topic vs optional with automatic area walk, then bob albums sync; (4) Migration C: convert ~/bob/podcasts.md to a root album (parent: [[root]], required area: {values: area}, automatic area walk) and backfill area across all 15 records with reviewer decision on ted_radio_hour (default [[fun]] vs [[dev]] or [[love]]), then bob albums sync/check and bob records check.

---

\## Feature proposal

Run the host-currency gate across apollo, athena, and mac, then apply the three live vault migrations (sase_blog_zettel choice rules, question root-album conversion, podcasts root-album conversion + 15-record area backfill) via one guarded tale with the two migration decisions.

Older installed bob binaries on apollo, athena, and mac reject rules, always_sets, and values: area as album_schema_invalid, and bob-cli ships on the daily release train; editing live ~/bob/ schemas cannot happen until all hosts pass the currency probes after bob-cli-10v lands.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-111: Adopt choice-field rules and root albums on live vault notes (sase_blog_zettel, question, podcasts) after host currency passes [open]"]
```
