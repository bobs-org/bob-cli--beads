# Bead: bob-cli-yd — Extend obsidian-beats-e2e with Bob Prose and a vimrc pass for the merged Outline live path, gB, and the Album Card Align button

[Bead Pages](../README.md) / bob-cli-yd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md) · **Size:** medium
**Created:** 2026-12-15 00:33:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y7][1] | Follow-up triaged from epic bob-cli-y7's phase notes |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y7/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-y7.5 (note #2) and bob-cli-y7.6 (note #3), both PROPOSED FOLLOW-UP,
and triaged together by the bob-cli-y7 land agent, because both are gaps in the same
live harness, bob-plugins scripts/obsidian-beats-e2e.cjs.

1. Give the e2e vault Bob Prose. Today the merged Outline's live-snapshot path is
   covered only by unit tests (scripts/test-ledger-tools-prose-outline-merged.cjs):
   live word counts, stubs, post-only headings from the live buffer, and the updating
   stamp. The e2e vault has no Bob Prose, so it paints report-only rows (68/68 and
   later 76/76 pass).
2. Add a vimrc-enabled pass. The e2e runs with vimMode off and no vimrc plugin, so the
   `gB` mapping (vault obsidian_vimrc.md `nnoremap gB :bob_align<CR>`) and the Album
   Card prose strip `⇄ Align` button are proven only by unit tests
   (scripts/test-ledger-tools-align-sheet.cjs) and the registered-command check, not by
   a live keypress. Drive `g B` in Live Preview and click the strip button, then assert
   that the Align sheet opens on the bound post.


Epic bob-cli-y7 shipped with green unit suites plus a live e2e that covers the main
flows: Outline-header chip → Align sheet → Enter adds a section, post bytes are
unchanged, and Undo restores the album byte for byte. These two additions give extra
live proof for entry points and paths the unit tests already cover, so they are not
landing blockers.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yd: Extend obsidian-beats-e2e with Bob Prose and a vimrc pass for the merged Outline live path, gB, and the Album Card Align button [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.land][1] | Confirm triage links and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
