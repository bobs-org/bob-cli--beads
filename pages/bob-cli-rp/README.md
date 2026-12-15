# Bead: bob-cli-rp — Ctrl+J/K section jumps target cabinet-absorbed catalog H2s without reveal (possible invisible cursor in Live Preview)

[Bead Pages](../README.md) / bob-cli-rp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qq.10.land` · **Size:** large
**Created:** 2026-11-27 18:17:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-s4][1] | Adjacent cabinet heading-navigation reveal work in the same 241al reveal path; a fix here could collide |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s4/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/613-plugin-section-jump.js jumpToSectionHeader vs plugins/bob-ledger-tools/src/240wg-plugin-cabinet-absorb-editor.js`

Found by the bob-cli-qq.10 land agent's integration review; not yet reproduced in real
Obsidian.

Since cabinets went live (bob-plugins 64268af9), Live Preview hides each claimed
catalog's `## Areas` / `## Projects` / `## Notebooks` / `## Albums` / `## Records` H2
plus its callout through a block `Decoration.replace` with `EditorView.atomicRanges`
(`plugins/bob-ledger-tools/src/240wg-plugin-cabinet-absorb-editor.js`). The cabinets
contract says heading navigation (`[[note#Projects]]`, the Outline pane, `#Records`)
calls the claim's `reveal()`, and that no motion may leave an invisible cursor.

bob-navigation-hotkeys' `Ctrl+J` / `Ctrl+K` section jump
(`src/613-plugin-section-jump.js` `jumpToSectionHeader`) scans raw editor lines
(`getSectionMapHeadingEntries` / `getSectionHeadingEntries`) and puts the cursor on the
target heading line. It never consults the absorption field. It can therefore target an
absorbed H2 and park the cursor at the hidden range's start, a boundary contact, which
never reveals. The new Section Map (bob-cli-rc) also lists those hidden headings.
bob-cli-rc's plan deliberately puts "headings hidden by decorations" out of scope, and
the cabinets plan never covered Ctrl+J/K.

Repro to run first: on an area note with child catalogs, in Live Preview with cabinets
live, press Ctrl+J from the card body until the next target is an absorbed `## Areas`.
Check whether the cursor is visible, what the next j/k does, and whether the Section Map
row lands anywhere sensible.

Then decide: skip absorbed headings in the scanner (needs a read-only ledger-tools api
the nav plugin can query), or call the claim's `reveal()` (open the cabinet and scroll
its header) the way link navigation does.


If confirmed, a Vim user on any area, project, or album note can land on an invisible or ambiguous cursor with Ctrl+J/K, which breaks the cabinets 'no invisible cursor' invariant through a navigation path neither epic tested.

## Notes

[2026-11-27T23:18:00Z · bob-cli-qq.10.land] RELATED: bob-cli-rc (Ctrl+J/K Section Map epic; its plan defers headings hidden by decorations, and its landing tale is still open, so coordinate scanner changes with it).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rp: Ctrl+J/K section jumps target cabinet-absorbed catalog H2s without reveal (possible invisible cursor in Live Preview) [ready]"]
```
