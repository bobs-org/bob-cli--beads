# Bead: bob-cli-cw — Copy card C/L row previews middle-truncate away '● K on this page' and draw the dot gray, not accent

[Bead Pages](../README.md) / bob-cli-cw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ct.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ct.land/README.md) · **Size:** small
**Created:** 2026-10-26 21:52:11 EDT · **Closed:** 2026-10-27 13:28:57 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ct][1] | epic that added the L row inheriting the C row's preview rendering |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ct/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-mac-capture Sources/RefsCore/RefsCopy.swift:149 (RefsCopyRow default .middle truncation; codeRow, linkPickerContentsRow) and Sources/BobMacCapture/Refs/RefsCopyCardView.swift:637 (plain Text(row.preview))`

Found by epic bob-cli-ct's land agent while reviewing bob-mac-capture CI render artifacts for run 40407215560 (commit 2764ec5). Evidence: `file:explicit:322b1400187c912a478f0c18` (refs-copy-card-link-rows-light.png).

In that render the card's catalog rows read:

- `5 blocks · ● 1 o…t, makefile, yaml`
- `9 links · ● 3 on…lopers.openai.com`

Both plans (`plan:202610/ref_code_block_copy.md` for C, `plan:202610/ref_link_copy.md` for L) specify `N … · ● K on this page · sites` with the dot in accent color. The mockups tail-truncate the site list.

Root cause:

- `RefsCopyRow.init` defaults `truncation: .middle` (Sources/RefsCore/RefsCopy.swift:149). Neither `codeRow` nor `linkPickerContentsRow` overrides it, so the middle elision drops the most useful part, "on this page".
- `RefsCopyCardView` draws `Text(row.preview)` as one plain run (Sources/BobMacCapture/Refs/RefsCopyCardView.swift:637), so the `●` never gets `Color.accentColor`. The picker rows (lines 193 and 381) do accent it.

Fix: give the C and L rows `.tail` truncation (or drop sites before page info), and render a leading `●` run in accent on those two rows. Then update the design fixtures and review the light and dark renders.


At the default card width the reader loses the page count that tells them whether C or L has something on the Highlights page they are reading; cosmetic, no payload is affected.

## Notes

[2026-10-27T17:28:57Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.land] Verified batch-18 Mac 3dbbbf9: codeRow and linkPickerContentsRow use tail truncation; onPageDotRange is restricted to C/L and previewText colors only that run with Color.accentColor. Reviewed RefsCore regression assertions and both green precommit run 40533608326 light/dark link-row renders: full 1/3 on this page counts remain visible and dots are blue. Snapshot 7153c48 and landed 3dbbbf9 have identical full trees. Later Shift-open and web-source-hint commits preserve the preview logic; latest master de57e2b CI 40545781911 passes through install. Landed run 40538557703 attempt 1 had an unrelated model-condition timeout; unchanged-SHA attempt 2 Test passes. That independent flake is now bob-cli-d4, not remaining Copy-card work.

## References

- file:explicit:322b1400187c912a478f0c18

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cw: Copy card C/L row previews middle-truncate away '● K on this page' and draw the dot gray, not accent [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][1] | Batch-18 planning: need candidate scope and actionability | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][2] | Lander: rank successor batch-17 candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
