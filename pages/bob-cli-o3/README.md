# Bead: bob-cli-o3 — Optional intention-card ghost on today's empty daily note

[Bead Pages](../README.md) / bob-cli-o3

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md) · **Size:** medium
**Created:** 2026-11-20 10:52:58 EST · **Closed:** 2026-11-21 19:16:33 EST

## Description

\## Feature proposal

The intention card (bob-plugins bob-ledger-tools, docs/intention-card.md) paints nothing when a note has none of `intentions`, `summary`, or `reflection`. Add a quiet one-line ghost, for example "＋ set today's intentions  o", on today's canonical daily note only (never on past days, period notes, or `all_time`), whose click or `o` opens the `==` card editor at the intention stage. The ghost must not hide native Properties (it owns no rows), must fail open like the rest of the property-card kit, and must disappear as soon as any field is set.

Proposed scope: bob-ledger-tools intention-card adapter and host mount condition, light/dark/narrow previews, unit tests plus a real-Obsidian e2e check, docs/intention-card.md, then `bob plugins sync -p bob-ledger-tools`.


plan:202611/period_intentions.md asks the adopt phase to record "an optional ghost on today's empty note" as a follow-up; the shipped card deliberately mounts only when a field is nonempty, and whether an empty-state prompt is wanted is Bryan's call. Proposed by bob-cli-nh.8 note #7; triaged by the bob-cli-nh land agent.

## Notes

[2026-11-22T00:16:33Z · bob-cli-o6.land] Closed by the bob-cli-o6 land agent per the epic plan's acceptance checklist. day-period-cards shipped the '＋ Set intentions' ghost on current AND future empty subjects (this proposal asked only for today), opening the card editor at the intention stage, owning no Properties rows, and failing open with the kit (bob-ledger-tools 1.146.0, eed318e). Verified in real Obsidian: o6.5's e2e 82/82 including display-ghost-opens-editor, the o6.6.1 walkthrough 65/65 on the final deployed tree, and this landing's own fresh 82/82 rerun on 9a15d52 (file:explicit:8290d9715c1214421e92b848).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-o3: Optional intention-card ghost on today's empty daily note [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-o6.land][1] | Epic plan acceptance requires closing this ghost proposal as superseded by day-period-cards; verify status first | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.land/README.md

<!-- sase:referenced-by:end -->
