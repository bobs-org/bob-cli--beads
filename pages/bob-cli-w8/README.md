# Bead: bob-cli-w8 — Record Card glossary strand claims -1 toggles a Records cabinet record cards do not have

[Bead Pages](../README.md) / bob-cli-w8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6b.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6b.cld/README.md) · **Size:** small
**Created:** 2026-12-09 10:09:05 EST · **Closed:** 2026-12-09 19:19:18 EST

## Description

\## Memory update

- **Path:** `glossary/record-card.md`

The Record Card strand says: "In Live Preview Vim normal mode, `-` arms the cabinet pick; `-1` toggles Records, and `--` steps the stack." That looks copied from the Album or Track card.

The plugin references disagree:

- bob-cli `docs/reference/plugins/cabinets.md` lists Records only on Album cards and the Track Card. It also says "A card with no extras but a compact details fold (record, notebook, ref, and a leaf area or project) treats that fold as its one ladder rung."
- `docs/reference/plugins/record-card.md` says "`-` arms the pick and `--` steps the details fold."

Proposed change: replace that sentence with "`-` arms the cabinet pick, `-0` toggles Properties, and `--` steps the details fold, the record card's single rung." The stale wording came in with commit 9c1af813 (bob-cli-sa.5, "update cabinet glossary and generated reference"). Regenerate `docs/reference/glossary.md` alongside it. If a Links cabinet ships on record cards (research:202612/record_sibling_links__cld.md), update the strand for that instead.

## Notes

[2026-12-10T00:19:18Z · bob-cli-wc.land] Fixed by bob-cli-wc phase links-cabinet (3f72131e): glossary/record-card.md now reads '-1 toggles Links on a linked record ... A record without Links keeps the details fold as its one rung', matching the shipped Links cabinet; docs/reference/glossary.md regenerated. Verified by bob-cli-wc.land via sase memory read glossary:record-card.

## References

- file:explicit:78e3da70c8de8bbd8d08bb6f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w8: Record Card glossary strand claims -1 toggles a Records cabinet record cards do not have [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
