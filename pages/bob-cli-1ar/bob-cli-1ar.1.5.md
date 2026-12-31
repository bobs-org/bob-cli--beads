# Bead: bob-cli-1ar.1.5 — Memory, guides, and an end-to-end check

[Bead Pages](../README.md) / [bob-cli-1ar.1](bob-cli-1ar.1.md) / bob-cli-1ar.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.md) · **Assignee:** `bob-cli-1ar.1.5` · **Size:** small
**Created:** 2026-12-30 01:31:33 EST · **Closed:** 2026-12-31 06:27:17 EST
**Plan:** [202612/capture\_one\_item.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md)

## Description

record-and-prove: apply the accepted memory changes, update the bob-cli guides, and prove split-then-capture against the real bob and the Mac app.

## Notes

[2026-12-31T11:27:17Z · bob-cli-1ar.1.5] Applied accepted memory changes (added decisions:one-item-leaves-through-bobs-split, marked decisions:mac-capture-is-a-thin-client superseded-in-part with back-link, updated glossary:capture, glossary:bulk-capture, glossary:capture-panel) and ran sase memory init. Added Ctrl-G Return / Edit -> Capture This Item to docs/guides/capture-from-your-mac.md and ran just docs-gen. Verified: just docs-check passed all gates (lint, generated drift, strict Zensical build, 336 pages / 1724 URL mentions, 130,424 offline lychee links with 0 errors, 325 edit links, 150 search smoke cases, tutorial, byte-stable CLI media, 449 passed / 1 skipped docs tests); cargo fmt --check, cargo test --test cli docs_reference (1/1), and cargo test --test cli capture::split (3/3) passed. Compared real workspace bob (grammar 67) against bob-mac-capture (aff4a3d8) fixtures and CaptureSplitResponse/HeldCaptureDraft contracts: CRLF+Unicode clamp, bulk/list middle items, singleton, edited-bullet rejoin proof, unfinished @+ neighbour, and all 4 refusal codes (split_linked, split_no_item, split_order, split_not_exact) matched with zero vault writes (HeldCaptureDraftTests's @café header is a unit-only UTF-8 splice fixture since Bob routes are ASCII). In identical temp vaults (BOB_NOW=2026-12-30 09:15:00), a 7-item mixed draft (@work, @errands, @cash %p1 + child bullet, ^sprint + child bullet, @home#Ideas nested list, @home+fence, =) sent one item at a time matched whole capture byte-for-byte; a 3-row %t template matched all blocks; a middle item beside unfinished @+ wrote only cash.md with neighbours untouched; a valid middle item then the rest matched whole capture byte-for-byte. Mac verification relies on green GitHub Actions macOS CI run 52946876133 on bob-mac-capture aff4a3d8 (scripts + macos jobs green) because bob-mac-capture AGENTS.md (456f0457) forbids agent builds on Bryan's MacBook (hypnos). No --epic-symbol entries remain. Manual check for Bryan (for sase bead return bob-cli-1ar): after just install-all, open Capture with a 3-item draft whose 3rd item is unfinished (e.g. @+), put caret in item 2, press Ctrl-G (item 2 lit, others dim, footer shows 'capture 2 of 3'), press Return (panel holds steady, only item 2 captures + notifies, panel stays open on the other 2 with '2 left', Cmd-Z does not bring item 2 back); confirm linked items (&-) refuse together and Esc rejoins an isolated item above the waiting row. Epic commits: bob-cli 18778a709 + this phase; bob-mac-capture b4a19f1f, 0da1bdfd, aff4a3d8.

## Dependencies

- **Depends on:** [bob-cli-1ar.1.4](bob-cli-1ar.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ar.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.5/README.md) | [bob-cli-1ar.1.5](bob-cli-1ar.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`10762f2`](https://github.com/bobs-org/bob-cli/commit/10762f23f178e3b6a1fd122ceb312261f51c44ea) | docs(capture): record one-item Ctrl-G Return split decision and guide | [bob-cli-1ar.1.5](bob-cli-1ar.1.5.md) | 2026-12-31 06:28:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ar.1.5][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.5/README.md

<!-- sase:referenced-by:end -->
