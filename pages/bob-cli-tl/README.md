# Bead: bob-cli-tl — Gap section pin reveal ignores caret moves: gapSectionPaintShouldRebuild skips update.selectionSet

[Bead Pages](../README.md) / bob-cli-tl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Size:** small
**Created:** 2026-12-03 06:48:01 EST · **Closed:** 2026-12-05 12:14:41 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-t2][1] | Closed Gap Notes epic whose da3fc66b added the Gaps section painter and its unregistered test |
| related | [bead:bob-cli-uy][2] | Same Gaps painter, distinct defect: invalid block-decoration ownership versus caret/cache refresh |
| related | [bead:bob-cli-v0][3] | Nearby gap-section paint defect (pin reveal ignores caret moves); fixes touch the same bob-ledger-tools gap-section files |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t2/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uy/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v0/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-s9.15.1.8.1 land agent (land--c) while auditing post-epic editor drift in bob-plugins b3d5b357.

`createGapSectionPaintExtension` (`plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js`, added by da3fc66b) builds a caret-sensitive decoration set: `buildGapSectionDecorations` computes `caretLine` from `view.state.selection.main.head` and skips the pin's `Decoration.replace` widget on that line (`caretLine !== lineNumber`, ~line 574), so the raw `**HH:MM**` pin is revealed for editing. The ViewPlugin's `update` passes `selectionSensitive: true` to the shared `updateTaskMarkDecorations` driver, but only after `gapSectionPaintShouldRebuild(update)` returns true, and that gate checks only `docChanged`, `viewportChanged`, the snooze refresh effect, the Live Preview field, and the file path. It never checks `update.selectionSet`. Compare `rootMarkShouldRebuild` in `279-plugin-root-marks.js` and the gcal events painter in `291-plugin-gcal-events.js`, which both include `update.selectionSet`.

Repro (Live Preview): open a canonical daily note whose `## Gaps` section has a pinned row (`- **HH:MM** ...`) with a cached Day Strip report. Put the cursor elsewhere, then move onto the pinned row with arrow keys or a click. The pin stays replaced by its widget, so the source does not reveal. It reveals only after a document or viewport change triggers a rebuild. Moving the cursor off the row leaves stale raw source in the same way.

The unit test `scripts/test-ledger-tools-gap-section.cjs` (7 tests, passes when run directly) is missing from package.json `test:unit`, so `npm test` never runs it.

Fix: add `update.selectionSet` to `gapSectionPaintShouldRebuild`, add a focused test that a selection-only update re-runs the caret-line reveal, register the test file in `test:unit`, rebuild bundles from fragments, run `npm test`, and run `bob plugins sync`.

---

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js gapSectionPaintShouldRebuild; scripts/test-ledger-tools-gap-section.cjs; package.json test:unit`

Found by the bob-cli-s9.15.1.8.1 land agent (land--c) while auditing post-epic editor drift in bob-plugins b3d5b357.

`createGapSectionPaintExtension` (`plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js`, added by da3fc66b) builds a caret-sensitive decoration set: `buildGapSectionDecorations` computes `caretLine` from `view.state.selection.main.head` and skips the pin's `Decoration.replace` widget on that line (`caretLine !== lineNumber`, ~line 574), so the raw `**HH:MM**` pin is revealed for editing. The ViewPlugin's `update` passes `selectionSensitive: true` to the shared `updateTaskMarkDecorations` driver, but only after `gapSectionPaintShouldRebuild(update)` returns true, and that gate checks only `docChanged`, `viewportChanged`, the snooze refresh effect, the Live Preview field, and the file path. It never checks `update.selectionSet`. Compare `rootMarkShouldRebuild` in `279-plugin-root-marks.js` and the gcal events painter in `291-plugin-gcal-events.js`, which both include `update.selectionSet`.

Repro (Live Preview): open a canonical daily note whose `## Gaps` section has a pinned row (`- **HH:MM** ...`) with a cached Day Strip report. Put the cursor elsewhere, then move onto the pinned row with arrow keys or a click. The pin stays replaced by its widget, so the source does not reveal. It reveals only after a document or viewport change triggers a rebuild. Moving the cursor off the row leaves stale raw source in the same way.

The unit test `scripts/test-ledger-tools-gap-section.cjs` (7 tests, passes when run directly) is missing from package.json `test:unit`, so `npm test` never runs it.

Fix: add `update.selectionSet` to `gapSectionPaintShouldRebuild`, add a focused test that a selection-only update re-runs the caret-line reveal, register the test file in `test:unit`, rebuild bundles from fragments, run `npm test`, and run `bob plugins sync`.


Live Preview users cannot reveal or edit a Gap Note pin by moving the caret onto it, and stale raw source can linger after the caret leaves. The gap-section unit suite never runs in npm test, so a regression there goes unnoticed.

## Notes

[2026-12-05T17:14:41Z · bryanbugyi34@gmail.com] Implemented the approved Gap Note pill refresh and verified build, tests, docs, and plugin sync.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tl: Gap section pin reveal ignores caret moves: gapSectionPaintShouldRebuild skips update.selectionSet [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1k8--2][1] | Confirm Gap Note pill bead is still open before verification and close | 1 |
| read-by | [agent:1k8--3][1] | Need Gap Note pill bead scope before fixing docs-check budget failures | 2 |
| read-by | [agent:1k8--code][1] | Confirm the approved implementation bead status and completion scope before closing it after verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1k8.md

<!-- sase:referenced-by:end -->
