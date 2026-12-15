# Bead: bob-cli-y7.6 — Align sheet, gB, and Align entry points (bob-plugins + vault vimrc)

[Bead Pages](../README.md) / [bob-cli-y7](README.md) / bob-cli-y7.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.6` · **Size:** medium
**Created:** 2026-12-14 20:28:13 EST · **Closed:** 2026-12-15 00:07:13 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

## Description

align-sheet: keyboard-first Align sheet driving bob prose align, the gB mapping, palette and Command Mode entries, the Outline header and Album Card Align chips, Undo through inverse ops, docs, and the e2e extension.

## Notes

[2026-12-15T05:06:45Z · bob-cli-y7.6] PROPOSED FOLLOW-UP: Undo after Align (or any Schema Card choice.add) is not byte-exact on an album whose choices field is an inline map — corroborates bob-cli-y0 with a second variant: choice.add rewrites `values: {intro: Intro, memory: Memory}` as a block, and its inverse choice.remove applies cleanly but leaves the block style (no reshaped-container restore span). Reproduced with plain `bob albums update` at bob-cli 644e50e, independent of Align; block-style maps (every live album and the bob-cli prose_align fixture) restore byte for byte.

[2026-12-15T05:06:51Z · bob-cli-y7.6] PROPOSED FOLLOW-UP: corroborates bob-cli-y1 (already tracked) — `bob albums update -i -` still refuses valid JSON whose emoji are 🔮 surrogate-pair escapes with "[envelope_malformed]: invalid unicode scalar" at bob-cli 644e50e (raw UTF-8 is accepted). The Align sheet and Schema Card send JSON.stringify output (raw UTF-8), so they are unaffected; scripts that build envelopes with Python json.dumps defaults hit it when replaying Align inverse_ops.

[2026-12-15T05:06:56Z · bob-cli-y7.6] PROPOSED FOLLOW-UP: the live e2e opens Align from the Outline header chip only — scripts/obsidian-beats-e2e.cjs runs with vimMode off and no vimrc plugin, so the `gB` mapping and the Album Card strip `⇄ Align` button are covered by unit tests (scripts/test-ledger-tools-align-sheet.cjs) and the registered-command check, not a live keypress; add a vimrc-enabled e2e pass if those entry points need live proof.

[2026-12-15T05:07:13Z · bob-cli-y7.6] align-sheet done in bob-plugins (bob-ledger-tools + bob-command-mode) and the vault vimrc. New fragments 242si-242sl: Align outline command (palette, Command Mode surface row, gB, Outline-header `⇄ Align N` chip after the album link only when N>0, and `⇄ Align` on the Album Card prose strip when bob has prose_align_v1). Opening resolves post/album/record like gb, saves post+album, runs `bob prose align NOTE -f json`; zero items -> Notice "Outline and album agree ✓", no sheet. Sheet rows start at defaults; j/k/arrows/Ctrl+N/P move, Space/Tab cycle, m match picker (frees the row that claimed the choice), x skip, d describe, Enter = `-w -e <token>` with -a/-d for changed rows in the album writer turn (apiAlbumUpdateApply gained a spawn option), s:structure last behind a confirm line naming moved track pages (reorder=yes), u replays inverse_ops through bob albums update (also seeded into the Schema Card undo), align_stale/stale_schema re-preview with a refusal line, preview refusals block Enter, Esc/q/Ctrl+[ back out. heading_stubs=never: no stub follow-up. Verified: new scripts/test-ledger-tools-align-sheet.cjs 22/22 over fixtures captured from a debug bob (preview/override/stale/applied/after); full npm test exit 0 (12283 unit pass, 48/48 perf) on origin/master 15221d0; npm run docs:check and bob-cli just docs-check pass; live xvfb e2e scripts/obsidian-beats-e2e.cjs 76/76 against a debug bob built from clean bob-cli master 644e50e: chip after album link, Enter adds a Gates section from a post-only heading, post SHA-256 unchanged after write and undo, u restores z.md byte for byte; light/dark screenshots reviewed. Docs: new docs/align-sheet.md (keys table, nav), links from prose-card, beats-sheet, albums, bob-command-mode, inventory regenerated. Vimrc: gB -> bob-ledger-tools:align-outline beside gb (vault-sync committed dca9cf491). Memory (glossary_update=yes): gB/Align added to glossary:prose-card and glossary:prose-album, sase memory init, and bob-cli docs/reference/glossary.md regenerated (also clears the drift y7.5 left). Deployed with bob plugins sync after the documented landed-build recovery (15221d0, no -F).

## Dependencies

- **Depends on:** [bob-cli-y7.5](bob-cli-y7.5.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md) | [bob-cli-y7.6](bob-cli-y7.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`222c6df`](https://github.com/bobs-org/bob-cli/commit/222c6df2784c9d92e6dfbd526752be43f1c13783) | docs(memory): add gB and the Align sheet to the prose glossary | [bob-cli-y7.6](bob-cli-y7.6.md) | 2026-12-15 00:13:19 EST |
| bob-plugins | [`bob-plugins@84b96e1`](https://github.com/bobs-org/bob-plugins/commit/84b96e1e12870baf565f49b07a354435538b8304) | feat(ledger-tools): add the Align sheet that previews and applies bob prose align | [bob-cli-y7.6](bob-cli-y7.6.md) | 2026-12-15 00:14:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.5][1] | Check whether align-sheet phase landed gB/Align before describing them in glossary | 2 |
| read-by | [agent:bob-cli-y7.6][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md

<!-- sase:referenced-by:end -->
