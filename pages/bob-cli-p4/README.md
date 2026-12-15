# Bead: bob-cli-p4 — BOM-prefixed album notes are never registered as albums

[Bead Pages](../README.md) / bob-cli-p4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-o6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.land/README.md) · **Size:** small
**Created:** 2026-11-21 19:22:17 EST · **Closed:** 2026-11-27 10:08:41 EST

## Description

Proposed by bob-cli-o6.3 (note #5, PROPOSED FOLLOW-UP) and triaged by the bob-cli-o6 land agent. projects::parse_frontmatter requires line 1 to be exactly '---', so an album file that starts with a UTF-8 BOM is never registered: bob albums tidy/sync/list never see it. The tidy planner itself preserves BOM bytes (unit-tested); only discovery needs to strip the BOM first. Pre-existing; no live album has a BOM today. Precedent: bob-cli-kf.4 made the bank month-note parser read frontmatter from BOM-stripped text.

---

\## Bug

- **Location:** `src/native/projects parse_frontmatter and album discovery`

Prepend EF BB BF to a valid album note; bob albums list no longer shows it and tidy/sync skip it

A BOM-saved album silently drops out of every album reader, index, and tidy pass

## Notes

[2026-11-23T01:47:45Z · bob-cli-pf.2.1.land] Props landing source audit at 3e480e4a: resolve_note_context calls projects::parse_frontmatter on raw Markdown, so this BOM gap now downgrades a valid BOM-prefixed album/reference/project to note even though PropsDocument parses it. Generic props must preserve ownership or refuse unresolved edits. The props landing repair plan will handle that boundary and coordinate any shared parser change here; this is new unsafe integration impact, not a claimed runtime reproduction.

[2026-11-27T15:08:41Z · 1h4] Triage 2026-11-27: 39661003 strips a BOM at projects/scan.rs:334 with a test at projects/tests/parse.rs:210; in a scratch vault, master bob albums list and albums tidy register a BOM-prefixed album exactly like a plain one.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p4: BOM-prefixed album notes are never registered as albums [closed]"]
```
