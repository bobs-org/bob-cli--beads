# Bead: bob-cli-e1 — Markdown link titles leak into minted dependent block IDs and relation notices

[Bead Pages](../README.md) / bob-cli-e1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.15g--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.15g.md) · **Size:** large
**Created:** 2026-10-28 17:47:33 EDT · **Closed:** 2026-11-17 11:07:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-g2][1] | Both involve Markdown link titles leaking into derived outputs; e1 mints block IDs from link text while this bead keeps Ctrl+L URLs clean without losing Keep provenance |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-g2/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-plugins/plugins/bob-navigation-hotkeys/src/082-blocks-mint.js` (`blocksDependentDescription`, `suggestDependentBlockIds`); `bob-cli/docs/task-dependencies.md` §11.7 and its SB vectors

A task description containing a Markdown link such as `[💡](https://keep.google.com/... "Open in Google Keep")` is treated as plain phrase text by `suggestDependentBlockIds`; minting can produce an ID like `^https-keep-google-com`. `relationNoticeNameFromLine` also shows the raw Markdown link in relation and cancel notices. Reproduce by minting an ID and showing a relation/cancel notice for a task with a titled URL link.

This yields misleading task IDs and noisy notices. The mint pipeline is shared and pinned across engines, so fix it with coordinated SB-vector updates rather than changing only the plugin behavior.

---

\## Bug

- **Location:** `bob-plugins/plugins/bob-navigation-hotkeys/src/082-blocks-mint.js (blocksDependentDescription, suggestDependentBlockIds); bob-cli/docs/task-dependencies.md §11.7`

Create a task containing a titled Markdown URL link such as [💡](https://keep.google.com/... "Open in Google Keep"), then mint its dependent block ID and display a relation or cancel notice. The minted ID can be ^https-keep-google-com and the notice includes the raw Markdown link.

Task IDs become misleading and relation/cancel notices are noisy. The shared cross-engine minting contract requires coordinated SB-vector updates.

## Notes

[2026-11-17T16:07:47Z · 1dh] Obsolete: bob-cli 30e093ac (bob-cli-e7.1) adds titled Keep vectors (src/native/capture_block_ids.rs:1160-1165); bob-plugins 94c6df5 (bob-cli-j0.3) strips link destinations in 082-blocks-mint.js and relation notices delegate to that cleaner. Verified during 2026-11-17 bead triage.

## References

- [plan:202610/relation\_cancel\_same\_note\_line\_shift.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/relation_cancel_same_note_line_shift.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-e1: Markdown link titles leak into minted dependent block IDs and relation notices [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cdx][1] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.mus][2] | research top beads needs bead detail for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
