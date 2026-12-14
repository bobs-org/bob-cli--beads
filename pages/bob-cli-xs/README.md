# Bead: bob-cli-xs — Prose Albums: bind an album to the post it feeds, and work its beats in story order

[Bead Pages](../README.md) / bob-cli-xs

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.land`
**Created:** 2026-12-13 18:15:10 EST · **Closed:** 2026-12-14 11:09:11 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/prose_albums.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md

<!-- sase:links:end -->

## Description

An ordinary album can name the one prose note it feeds. Its records then carry an explicit role, host, cue and order that survive being placed, every generated list follows the story, and Bryan can see, place, park, re-host and reorder beats from inside the post without bob ever writing a byte of it. `sase_blog_zettel` drives `sase_blog_contents` this way, migrated with every existing note intact.

## Notes

[2026-12-14T00:47:43Z · research.98.plan--code] The blog album's Future Work section merged into How I use SASE in ~/bob commit 8818d8a28, before the migration phase started (plan:202612/merge_future_into_how_i_use.md). The new section count, heading numbers and placement source are in the notes on bob-cli-xs.12 and bob-cli-xs.13.

[2026-12-14T13:44:35Z · ir--code] DISCOVERED ISSUE: bob-plugins scripts/test-prose-field-roles.cjs has failed since 55bb30e1 (xs.8, prose beat hosts) and still fails on master d61306de; it passes at the parent commit 27b268c5. The lint stops at its first unmarked control (at 55bb30e1 that is bob-ledger-tools/src/242sb-plugin-record-card-beats.js:122, now line 130), and by reading the source 242se-plugin-beats-sheet-dom.js:182 also has no bob-text role comment within the previous 3 lines. Impact: the test gate is red for every bob-plugins change. 241ts-plugin-snapshot-sheet.js:149 has the same gap and is noted on bob-cli-xt. Found while implementing plan:202612/successor_cancel_reason_layout.md; not caused by it.

[2026-12-14T14:38:53Z · 1mm--code] DISCOVERED ISSUE: bob-cli `just docs-check` fails its generated-drift gate on master 48ca45ad (bob-cli-xs.13, 'docs(memory): record prose albums and where placement facts live'): 'out of date: docs/reference/glossary.md' and 'out of date: docs/develop/decisions.md'. The memory edit landed without regenerated pages. bob-plugins `npm run docs:check` fails the same way, because it checks against a bob-cli master clone. Fix: run `just docs-gen` and commit those two pages. Found by 1mm--code on 2026-12-14; docs-check passes on the parent 9caf42b2.

[2026-12-14T14:58:17Z · bob-cli-xs.land] LANDING REVIEW (bob-cli-xs.land, 2026-12-14). The epic is not complete yet. The bob-cli side is. The Beats sheet and Record Card miss parts of the approved design, so a lander tale finishes them and closes this epic.

VERIFIED
- All 13 phase beads, their notes, the epic's commits, and the five authorized memory notes.
- Live vault, read-only: `bob prose cues` shows 5 of 71 placed in story order, `bob albums check` has 0 errors and 0 warnings, `bob albums sync -d` plans nothing, and the post has no arrow lines left.
- `just check` exits 0 and `just docs-check` passes on the tree with the integration edits below. No --epic-symbol entries.
- bob returns a `prose` plan with every write that equals the next `bob albums list` plan exactly, fingerprints included (checked on a scratch vault).

INTEGRATED BY THE LANDER
- `bob prose cues` on an unbound note now names `prose.set` and the card editor's `b` key beside the YAML (bob-cli-xs.6 note #2).
- Regenerated docs/reference/glossary.md and docs/develop/decisions.md, which were missing this epic's memory notes.

REMAINING, CAUSED BY THIS EPIC (in the tale)
- Typing `q` in the Beats sheet's cue box closes it and drops the text.
- J moves a beat up and K down, the reverse of j/k and every other editor; a second J or K pressed during a write is dropped.
- A fast place/undo/place can be refused as stale (bob-cli-xs.13 note #5). Reproduced: the overlay settles on the first write's report while the second is still running.
- `h` on an anchor re-hosts its folds instead of making it a fold, and does nothing on an anchor with no folds.
- No cue prompt after triaging a seed.
- The stranded-folds sheet has no "do the same to them" choice.
- Seeds and folds can't go into a section with no anchor, which bob allows. The one live seed is in such a section.
- Enter doesn't open the post when the sheet was opened from a record or the album.
- Carries and host chips are only in the `=` editor, not on the Record Card in the note.
- Two text controls lack a bob-text role (note #2 above).

FOLLOW-UP TRIAGE
- New tasks: bob-cli-xz (xs.2 #1), bob-cli-y0 (xs.4 #1), bob-cli-y1 (xs.5 #1), bob-cli-y2 (xs.7 #3), bob-cli-y3 (xs.9 #1).
- Already filed, evidence added: bob-cli-s6 (xs.3 #2), bob-cli-s2 (xs.6 #1), bob-cli-rh and bob-cli-vi (xs.7 #4, xs.10 #4), bob-cli-wz (xs.13 #6).
- Not this epic: the ref-reparent and parentRuleKindOf failures (xs.10 #2 and #3) and the bob-articles and bob-project-tasks bundle ceilings come from bob-cli-xt and are already noted there.
- Declined: trimming the list JSON (xs.1 #1). The live `prose` object is 44 KB against a 40 KB budget. `bob albums list` got no slower, and every row field is used by the plugin, so the overage is accepted.
- Deploying the two xs.13 fixes (xs.13 #4): athena and the Mac now have them; apollo doesn't yet.

[2026-12-14T15:31:06Z · 1mm--code] Follow-up to the 48ca45ad generated-docs drift note above: resolved on master by 56689422 and 2b25178d; `just docs-check` passes there.

[2026-12-14T16:09:11Z · bob-cli-xs.land] Finished by plan:202612/finish_beats_sheet.md (bob-plugins, bob-ledger-tools 1.187.32). Every gap in landing note #4 is fixed: the sheet adopts the plan bob returns and queues every gesture, so fast place/undo/place and JJJ are never refused or dropped; J is down and K is up; h makes an anchor a fold and brings its folds, and No host is offered where a section has no other anchor; triaging a seed opens its cue box, where q is text; the stranded-folds sheet has one same-for-them button; Enter opens the post from a record or the album; the Record Card in the note shows Carries and host chips; the text controls have their bob-text roles. Also fixed on the way: Esc on the stranded-folds sheet closed the Beats sheet too, each repaint scrolled the list to the top, the notice and Undo sat out of sight under a long list, and the cabinet's batch undo left a second undo and a stale row. VERIFIED: npm test 0 failures (12151 + 48 pass), npm run docs:check passes, scripts/obsidian-beats-e2e.cjs passes 51 checks in real Obsidian with the post's bytes unchanged, light and dark screenshots reviewed. LIVE: on sase_blog_contents, one beat moved with J and undone with u; the post, the album, and all 75 records were byte-identical afterwards. No --epic-symbol entries. ACCEPTED: the live prose JSON is 44 KB against a 40 KB budget (see note #4).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-xs.1](bob-cli-xs.1.md) | The \`prose:\` binding, the pure beat plan, checks and JSON | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.10](bob-cli-xs.10.md) | The Beats sheet, opened on the section you are writing | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.11](bob-cli-xs.11.md) | Reorder, re-host, move and triage from the Beats sheet | ✓ closed | medium | 2026-12-13 | 1 | 7 |
| [bob-cli-xs.12](bob-cli-xs.12.md) | Migrate sase\_blog\_zettel on the live vault | ✓ closed | medium | 2026-12-13 | 1 | 0 |
| [bob-cli-xs.13](bob-cli-xs.13.md) | Retire the arrow lines, settle memory, accept on the live vault | ✓ closed | medium | 2026-12-13 | 1 | 2 |
| [bob-cli-xs.2](bob-cli-xs.2.md) | One guarded envelope that updates several records | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.3](bob-cli-xs.3.md) | Structural rules on typed writes, and \`bob records reorder\` | ✓ closed | medium | 2026-12-13 | 1 | 2 |
| [bob-cli-xs.4](bob-cli-xs.4.md) | The \`prose.set\` album op, scaffolding and contract locks | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.5](bob-cli-xs.5.md) | Story order in the index, tracks and PDF editions | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.6](bob-cli-xs.6.md) | \`bob prose cues\`, the terminal view of the plan | ✓ closed | small | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.7](bob-cli-xs.7.md) | The album pill and the Beats cabinet on the Prose Card | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.8](bob-cli-xs.8.md) | Carries, host chips and the anchor picker on the Record Card | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xs.9](bob-cli-xs.9.md) | The Prose row and lock badges on the Schema Card | ✓ closed | medium | 2026-12-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xs: Prose Albums: bind an album to the post it feeds, and work its beats in story order [closed]"]
    n1["bob-cli-xs.1: The `prose:` binding, the pure beat plan, checks and JSON [closed]"]
    n2["bob-cli-xs.10: The Beats sheet, opened on the section you are writing [closed]"]
    n3["bob-cli-xs.11: Reorder, re-host, move and triage from the Beats sheet [closed]"]
    n4["bob-cli-xs.12: Migrate sase_blog_zettel on the live vault [closed]"]
    n5["bob-cli-xs.13: Retire the arrow lines, settle memory, accept on the live vault [closed]"]
    n6["bob-cli-xs.2: One guarded envelope that updates several records [closed]"]
    n7["bob-cli-xs.3: Structural rules on typed writes, and `bob records reorder` [closed]"]
    n8["bob-cli-xs.4: The `prose.set` album op, scaffolding and contract locks [closed]"]
    n9["bob-cli-xs.5: Story order in the index, tracks and PDF editions [closed]"]
    n10["bob-cli-xs.6: `bob prose cues`, the terminal view of the plan [closed]"]
    n11["bob-cli-xs.7: The album pill and the Beats cabinet on the Prose Card [closed]"]
    n12["bob-cli-xs.8: Carries, host chips and the anchor picker on the Record Card [closed]"]
    n13["bob-cli-xs.9: The Prose row and lock badges on the Schema Card [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n1 -.-> n7
    n1 -.-> n8
    n1 -.-> n9
    n1 -.-> n10
    n1 -.-> n11
    n2 -.-> n3
    n3 -.-> n5
    n4 -.-> n5
    n6 -.-> n7
    n7 -.-> n4
    n7 -.-> n12
    n8 -.-> n4
    n8 -.-> n13
    n9 -.-> n4
    n10 -.-> n4
    n11 -.-> n2
    n12 -.-> n2
    n13 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.1/README.md) | [bob-cli-xs.1](bob-cli-xs.1.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.10/README.md) | [bob-cli-xs.10](bob-cli-xs.10.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.11.md) | [bob-cli-xs.11](bob-cli-xs.11.md) | 7 |
| [bbugyi200.athena.bob-cli-xs.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.12.md) | [bob-cli-xs.12](bob-cli-xs.12.md) | 0 |
| [bbugyi200.athena.bob-cli-xs.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md) | [bob-cli-xs.13](bob-cli-xs.13.md) | 2 |
| [bbugyi200.athena.bob-cli-xs.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.2/README.md) | [bob-cli-xs.2](bob-cli-xs.2.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md) | [bob-cli-xs.3](bob-cli-xs.3.md) | 2 |
| [bbugyi200.athena.bob-cli-xs.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.4/README.md) | [bob-cli-xs.4](bob-cli-xs.4.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.5/README.md) | [bob-cli-xs.5](bob-cli-xs.5.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.6/README.md) | [bob-cli-xs.6](bob-cli-xs.6.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.7/README.md) | [bob-cli-xs.7](bob-cli-xs.7.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.8/README.md) | [bob-cli-xs.8](bob-cli-xs.8.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md) | [bob-cli-xs.9](bob-cli-xs.9.md) | 1 |
| [bbugyi200.athena.bob-cli-xs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md) | [bob-cli-xs](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cbb309e`](https://github.com/bobs-org/bob-cli/commit/cbb309e5ebd2b60753b3da38d350635709c97111) | feat(records): update several records in one guarded envelope | [bob-cli-xs.2](bob-cli-xs.2.md) | 2026-12-13 19:11:30 EST |
| bob-cli | [`27a9925`](https://github.com/bobs-org/bob-cli/commit/27a9925cfd2eccccb698ba11c23ae4732389c4df) | feat(albums): bind an album to the post it feeds | [bob-cli-xs.1](bob-cli-xs.1.md) | 2026-12-13 19:49:20 EST |
| bob-cli | [`f36036e`](https://github.com/bobs-org/bob-cli/commit/f36036e4e226ca9882b4b8f55eb06af7c01cf2f7) | feat(albums): bind a prose album with prose.set | [bob-cli-xs.4](bob-cli-xs.4.md) | 2026-12-13 20:45:59 EST |
| bob-cli | [`0547d1e`](https://github.com/bobs-org/bob-cli/commit/0547d1ea18587f6a03b63a885b25203e14c5d744) | feat(prose): show the beats an album feeds a note | [bob-cli-xs.6](bob-cli-xs.6.md) | 2026-12-13 20:48:35 EST |
| bob-plugins | [`bob-plugins@f73c112`](https://github.com/bobs-org/bob-plugins/commit/f73c112e31960bdde3a982c8b78784c802e91579) | feat(ledger-tools): show an album's beats on the post it feeds | [bob-cli-xs.7](bob-cli-xs.7.md) | 2026-12-13 21:05:38 EST |
| bob-plugins | [`bob-plugins@7f879b3`](https://github.com/bobs-org/bob-plugins/commit/7f879b37267fcef95aeeb97a1f11ed8a58478170) | feat(ledger-tools): bind an album to a prose note from its editor | [bob-cli-xs.9](bob-cli-xs.9.md) | 2026-12-13 22:17:37 EST |
| bob-cli | [`54552f2`](https://github.com/bobs-org/bob-cli/commit/54552f2d2b63f3a8a2a6f86350ccccaa068a140e) | feat(albums): put a prose album's pages in story order | [bob-cli-xs.5](bob-cli-xs.5.md) | 2026-12-13 22:53:05 EST |
| bob-cli | [`788b4d6`](https://github.com/bobs-org/bob-cli/commit/788b4d6994c15885d6f0666bb2e6e017ad1dd5c9) | feat(records): keep a prose album's draft whole on typed writes | [bob-cli-xs.3](bob-cli-xs.3.md) | 2026-12-13 23:18:52 EST |
| bob-cli | [`4a2d594`](https://github.com/bobs-org/bob-cli/commit/4a2d59447f982bb3189158cce44f4e572239cc94) | docs(reference): trim the JSON outputs page under its word cap | [bob-cli-xs.3](bob-cli-xs.3.md) | 2026-12-13 23:35:50 EST |
| bob-plugins | [`bob-plugins@55bb30e`](https://github.com/bobs-org/bob-plugins/commit/55bb30e16647465e6ec22a21e3d4c865d2a2d9d5) | feat(record-card): add prose beat hosts and stranded-fold resolution | [bob-cli-xs.8](bob-cli-xs.8.md) | 2026-12-14 00:21:07 EST |
| bob-plugins | [`bob-plugins@e601306`](https://github.com/bobs-org/bob-plugins/commit/e6013060148f7636fc7134758baff140f3c1f3e8) | feat(beats): add the keyboard-first Beats sheet | [bob-cli-xs.10](bob-cli-xs.10.md) | 2026-12-14 00:55:21 EST |
| bob-plugins | [`bob-plugins@e955fcb`](https://github.com/bobs-org/bob-plugins/commit/e955fcb4e70a78914daf362bdd5dbdeaf683aa16) | feat(beats): add guarded sheet arrangement workflows | [bob-cli-xs.11](bob-cli-xs.11.md) | 2026-12-14 01:39:06 EST |
| bob-plugins | [`bob-plugins@adcb6f0`](https://github.com/bobs-org/bob-plugins/commit/adcb6f0f4dbdd27103a549ee9154c41b6d121396) | test(plugins): assert Beats sheet caret section expansion | [bob-cli-xs.11](bob-cli-xs.11.md) | 2026-12-14 02:08:11 EST |
| bob-plugins | [`bob-plugins@4f08726`](https://github.com/bobs-org/bob-plugins/commit/4f087262214bd98dd0dd45949baa0aaea9e64d07) | fix(beats): report sheet opening failures | [bob-cli-xs.11](bob-cli-xs.11.md) | 2026-12-14 02:25:32 EST |
| bob-plugins | [`bob-plugins@c0f2059`](https://github.com/bobs-org/bob-plugins/commit/c0f20595cd2a82a99bf9082171124b984c302e44) | fix(ledger-tools): diagnose Beats sheet open and click failures | [bob-cli-xs.11](bob-cli-xs.11.md) | 2026-12-14 02:36:11 EST |
| bob-plugins | [`bob-plugins@ec99f8c`](https://github.com/bobs-org/bob-plugins/commit/ec99f8c7ec507e97afcdd698dc7cbcd46115b256) | test(bob-plugins): expand Beats sheet click diagnostics | [bob-cli-xs.11](bob-cli-xs.11.md) | 2026-12-14 03:01:55 EST |
| bob-plugins | [`bob-plugins@6003871`](https://github.com/bobs-org/bob-plugins/commit/600387105e218aa8890c8e6fa752f3d7eba8220f) | test(beats): query controls from mounted sheet root | [bob-cli-xs.11](bob-cli-xs.11.md) | 2026-12-14 03:14:35 EST |
| bob-plugins | [`bob-plugins@3221d6c`](https://github.com/bobs-org/bob-plugins/commit/3221d6c206d6f8369f1f29dd85313023a36d2a42) | test(beats): target modal-owned controls in live proof | [bob-cli-xs.11](bob-cli-xs.11.md) | 2026-12-14 04:10:18 EST |
| bob-cli | [`48ca45a`](https://github.com/bobs-org/bob-cli/commit/48ca45adc0a3dfbbd243da49d4ec2b666054bb4a) | docs(memory): record prose albums and where placement facts live | [bob-cli-xs.13](bob-cli-xs.13.md) | 2026-12-14 09:27:34 EST |
| bob-plugins | [`bob-plugins@e0fd2b8`](https://github.com/bobs-org/bob-plugins/commit/e0fd2b8e90ad5e11e6f999b038df1256b6a9e811) | fix(ledger-tools): keep Beats undo and the caret right after placing | [bob-cli-xs.13](bob-cli-xs.13.md) | 2026-12-14 09:28:12 EST |
| bob-cli | [`5668942`](https://github.com/bobs-org/bob-cli/commit/56689422cf26755370e2c066c0b3255884f8930b) | fix(prose): name the prose.set op when a note has no album | [bob-cli-xs](README.md) | 2026-12-14 10:00:53 EST |
| bob-plugins | [`bob-plugins@0e7a99d`](https://github.com/bobs-org/bob-plugins/commit/0e7a99dfb98fc9856f6bae7de0f532e90ba2c06d) | feat(beats): finish the Beats sheet and show beat chips on the Record Card | [bob-cli-xs](README.md) | 2026-12-14 11:10:09 EST |
| bob-cli--plans | [`bob-cli--plans@d77ddc8`](https://github.com/bobs-org/bob-cli--plans/commit/d77ddc8e753f1a0c0b06d604cf0e5b83095f8903) | docs(plans): mark the prose albums epic done | [bob-cli-xs](README.md) | 2026-12-14 11:10:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mm--code][1] | Check whether the 48ca45ad generated-docs drift is already recorded on its epic | 1 |
| read-by | [agent:bob-cli-xs.1][2] | Epic overview and sibling phases | 1 |
| read-by | [agent:bob-cli-xs.13][3] | Confirm the parent epic is still open | 2 |
| read-by | [agent:bob-cli-xs.2][4] | Parent epic context for the phase | 1 |
| read-by | [agent:bob-cli-xs.3][5] | Resolving the rebase conflict for this phase's stitch | 1 |
| read-by | [agent:bob-cli-xs.5][6] | Find the epic's pilot conversion rules for the scratch proof | 2 |
| read-by | [agent:bob-cli-xs.6][7] | Check which sibling phases are running, to avoid conflicts | 1 |
| read-by | [agent:bob-cli-xs.9][8] | epic progress and notes | 2 |
| read-by | [agent:bob-cli-xs.land][9] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:ir--code][10] | Check the prose albums epic status and notes before appending a discovered issue | 1 |
| read-by | [agent:research.6m.cld][11] | Check the parallel epic the snapshots task names | 1 |
| read-by | [agent:research.6m.final][12] | Confirm the prose-albums epic ID and phase overlap for prose-note-snapshots parallelism guidance | 1 |
| read-by | [agent:research.6m.gem][13] | Understand Prose Albums epic (bob-cli-xs, misread as x5 in task notes) to ensure parallel compatibility with prose card, cabinets, and prose editor | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.5/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.6/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.cld/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.final/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.gem/README.md

<!-- sase:referenced-by:end -->
