# Bead: bob-cli-uc — Track Card: make the shipped card own the track page, then make it beautiful

[Bead Pages](../README.md) / bob-cli-uc

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ju](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ju.md) · **Assignee:** `bob-cli-uc.land`
**Created:** 2026-12-04 06:15:18 EST · **Closed:** 2026-12-04 17:49:51 EST
**Plan:** [202612/track\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/track_card.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:03377d0abeb3dbbb5d77c0b9 | attached via sase artifact create --bead |
| related | file:explicit:302887b85c5c082080fda326 | attached via sase artifact create --bead |
| related | file:explicit:325e3a154f2595f0f02e27d9 | attached via sase artifact create --bead |
| related | file:explicit:8de10b62c3d5e060a40de4d7 | attached via sase artifact create --bead |
| related | file:explicit:a979f64133dc9dc70fe68a5c | attached via sase artifact create --bead |
| related | file:explicit:cbc2ce11f7c6036373f0097c | attached via sase artifact create --bead |
| related | file:explicit:da9f3bdc088eac51aba98e9c | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md

<!-- sase:links:end -->

## Description

Opening any album track in desktop Obsidian shows exactly one Track Card in place of native Properties, the inline title, the stored walk line, and the stored `[!track]` callout, in Live Preview and Reading view, with a cold or warm report. The card answers what collection this is, what is here, where to go next, and where changes belong. Source mode and every card-less reader still see clean stored bytes, a real-Obsidian e2e proves all of it, and "Track Card" is its own glossary term instead of an alias of Album Track.

## Notes

[2026-12-04T14:43:12Z · bob-cli-uc.2.1.land] DISCOVERED ISSUE: From bob-cli-uc.2.1.2 note #3 and bob-cli-uc.2.1.3 note #2 (same proposal): populated Track pages show the stored <!-- bob:track v1 sha256:... --> writer trailer as grey source text below the final record in desktop Live Preview; Reading hides it. Both real-Obsidian screenshots in those phase notes show it. The uc.2.1 land audit confirmed the current bundle hash matches the ownership report. This is outside header ownership and belongs with this epic’s remaining body polish (uc.4): preserve the writer bytes and digest, and consider a track-surface-scoped trailer decoration with Source/fallback restoration. Empty-track adjacent trailers already belong to the header claim; do not break that special case. No separate task was created because the active outer Track Card epic owns the remaining body presentation.

[2026-12-04T21:13:13Z · bob-cli-uc.land] LAND AUDIT (bob-cli-uc.land): Read the epic, its DISCOVERED ISSUE note, all five phases plus nested epic uc.2.1 (already landed with its own audited follow-ups) and every note, and plan:202612/track_card.md. Inspected bob-cli e05de38ae/0af091a40 and bob-plugins b896064b..9ff8e387 (card-head e96f8811, card-floor bd0b546c/58800254/2d01b203/e8fb1e62/ce4d7528, acceptance 9ff8e387) at current HEAD source. Governing decisions (album-tracks-are-stored-projections, cabinets-absorb-catalogs-at-render-time, tree-notes-walk-sibling-rings, release train) are honored; memory edits are limited to the four approved glossary strands, and decisions are unchanged. bob-cli track-bytes is verified: split header goldens, latest/breakdown JSON, and the legacy-v1 stale regression test. The writer-trailer DISCOVERED ISSUE was addressed in uc.4 (track-surface line class). No --epic-symbol entries.

INTEGRATION: Since the epic started, bob-cli added 2448cc678 (tracks write parent; glossary album-track updated) and capture sigil commits 76cb35158/b6c3fdbb3. bob-plugins added 34f42009 (parent is a managed track key, already integrated), 00a5cde2, 7df35a63, and 90187e52 (unrelated). Lander fix: uc.5's glossary split (0af091a40) never regenerated docs/reference/glossary.md, so bob-docs check failed on master with generated drift. Regenerated it with bob-docs gen (Track Card term, album-track aliases, property-card and cabinet text); bob-docs check now passes.

FOLLOW-UP OUTCOMES: (1) uc.4 #2 task-link-marks viewport CPU timing variance: semantic duplicate of ready flake bob-cli-rh, corroborated with sase bead +1 and evidence ref file:explicit:83422d7b77ee554da65b57d2; not caused by this epic. (2) Reviewer observation that an 'orphan' item state would read Needs refresh: declined, because orphans are reported in a separate tracks.orphans list and never appear as a matching tracks.items[] entry. No other PROPOSED FOLLOW-UP entries exist on uc.1-uc.5.

REMAINING EPIC WORK (caused by this epic, verified in source): new-shape tally truncated at 'Every'; cold-report noun trimming the trailing s; empty-strip casing; kicker wrap CSS; provenance live region rebuilt with no outcome announcements; empty-track trailer guard off by one (1-based vs 0-based), and the trailer is hidden in fallback layout; narrow rail drops prev/next and paints the arrows on the album link; two-field arm always shows the wrap glyph; Track Records cabinet shows a false 'syncing' badge and Sync action beside the provenance slot; zero-row Records cabinet; docs rail wording; forced-colors current chip. Planned as one landing tale that also performs the closeout.

[2026-12-04T22:49:51Z · bob-cli-uc.land--1] Land audit: all five phases, nested uc.2.1, and their notes were reviewed; governing decisions were honored; the glossary split and generated glossary docs were reconciled.

Fixes in bob-plugins cbbf8a3939144c9d44a63a53497e69db7205ceb8: (1) preserve Every in new-shape tallies while parsing legacy linked titles; (2) resolve singulars from report/local record without trimming a trailing s; (3) correct empty-strip field casing; (4) keep the kicker on one line; (5) retain a live region across repaint and announce settled refresh outcomes; (6) hide the writer trailer only under an owned header and restore it in fallbacks; (7) keep real prev/next rail links and k/n at narrow widths; (8) remove the two-field wrap glyph; (9) remove false Records syncing state/action and omit an empty cabinet; (10) mark current track chips in forced colors; (11) update Track Card and cabinet docs.

Follow-ups: the task-link-marks timing variance was corroborated to bob-cli-rh; the orphan concern was declined because orphans never appear in tracks.items[]; a separate tree-index timing overrun was recorded on uc.5 after one 32.02 ms result, with the targeted rerun and final perf suite passing.

Verification: final npm run build, build:check, and npm test passed (11,293 unit tests and 47 perf tests); plugin docs inventory and npm run docs:check passed; bob-cli just docs-check passed (450 passed, 1 skipped). Real Obsidian passed full light 278/278, floor dark 42/42, and acceptance dark 46/46, including the 360px pane. bob plugins sync without -F deployed main.js and styles.css. The three reports and four narrow screenshots are attached to this epic.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-uc.1](bob-cli-uc.1.md) | Honest stored header and additive track report fields (bob-cli) | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [bob-cli-uc.2](bob-cli-uc.2.md) | Mount the shipped Track Card reliably in both views (bob-plugins) | ✓ closed | large | 2026-12-04 | 1 | 0 |
| [bob-cli-uc.3](bob-cli-uc.3.md) | Header polish, truthful state, and actions (bob-plugins) | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [bob-cli-uc.4](bob-cli-uc.4.md) | Cabinets, rail, and body styling (bob-plugins) | ✓ closed | medium | 2026-12-04 | 1 | 5 |
| [bob-cli-uc.5](bob-cli-uc.5.md) | Acceptance matrix, docs, and the glossary split | ✓ closed | medium | 2026-12-04 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uc: Track Card: make the shipped card own the track page, then make it beautiful [closed]"]
    n1["bob-cli-uc.1: Honest stored header and additive track report fields (bob-cli) [closed]"]
    n2["bob-cli-uc.2: Mount the shipped Track Card reliably in both views (bob-plugins) [closed]"]
    n3["bob-cli-uc.2.1: Make Track Card mounts and header ownership reliable [closed]"]
    n4["bob-cli-uc.2.1.1: Split the Track Card host and establish the real Obsidian harness [closed]"]
    n5["bob-cli-uc.2.1.2: Mount local-first Track Cards in Live Preview and Reading [closed]"]
    n6["bob-cli-uc.2.1.3: Absorb only verified track headers and prove the complete ownership contract [closed]"]
    n7["bob-cli-uc.3: Header polish, truthful state, and actions (bob-plugins) [closed]"]
    n8["bob-cli-uc.4: Cabinets, rail, and body styling (bob-plugins) [closed]"]
    n9["bob-cli-uc.5: Acceptance matrix, docs, and the glossary split [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n7
    n2 -.-> n7
    n4 -.-> n5
    n5 -.-> n6
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.1/README.md) | [bob-cli-uc.1](bob-cli-uc.1.md) | 1 |
| [bbugyi200.athena.bob-cli-uc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.md) | [bob-cli-uc.2](bob-cli-uc.2.md) | 0 |
| [bbugyi200.athena.bob-cli-uc.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.1/README.md) | [bob-cli-uc.2.1.1](bob-cli-uc.2.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-uc.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.2/README.md) | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 3 |
| [bbugyi200.athena.bob-cli-uc.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.3/README.md) | [bob-cli-uc.2.1.3](bob-cli-uc.2.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-uc.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md) | [bob-cli-uc.2.1](bob-cli-uc.2.1.md) | 2 |
| [bbugyi200.athena.bob-cli-uc.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.3/README.md) | [bob-cli-uc.3](bob-cli-uc.3.md) | 1 |
| [bbugyi200.athena.bob-cli-uc.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.4.md) | [bob-cli-uc.4](bob-cli-uc.4.md) | 5 |
| [bbugyi200.athena.bob-cli-uc.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.5/README.md) | [bob-cli-uc.5](bob-cli-uc.5.md) | 2 |
| [bbugyi200.athena.bob-cli-uc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md) | [bob-cli-uc](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b896064`](https://github.com/bobs-org/bob-plugins/commit/b896064b59ebd235da8376c8b3ac42aaffc81150) | feat(track-card): split host into fragments and establish real-Obsidian baseline harness | [bob-cli-uc.2.1.1](bob-cli-uc.2.1.1.md) | 2026-12-04 06:47:12 EST |
| bob-cli | [`e05de38`](https://github.com/bobs-org/bob-cli/commit/e05de38ae8b5673e2054adad77c681c9a8e8beab) | feat(albums): report track summaries and clarify stored header | [bob-cli-uc.1](bob-cli-uc.1.md) | 2026-12-04 06:48:06 EST |
| bob-plugins | [`bob-plugins@6f0b642`](https://github.com/bobs-org/bob-plugins/commit/6f0b64262a05419d38990d0dbd130257b60ce337) | feat(tracks): mount local-first Track Cards in previews | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 2026-12-04 07:22:07 EST |
| bob-plugins | [`bob-plugins@af7ac7c`](https://github.com/bobs-org/bob-plugins/commit/af7ac7c4a0fd75dc167fb3a65db88b90cd9b3c36) | fix(e2e): harden Track mounts Obsidian harness startup and gating | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 2026-12-04 07:44:30 EST |
| bob-plugins | [`bob-plugins@512e65b`](https://github.com/bobs-org/bob-plugins/commit/512e65b9a96c8b7fdc4b6a3814d306fb7d91f185) | fix(e2e): pass real-Obsidian Track mounts acceptance | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 2026-12-04 08:33:25 EST |
| bob-plugins | [`bob-plugins@7f7abc5`](https://github.com/bobs-org/bob-plugins/commit/7f7abc5af35b7d8791f1ec59e2069c50f50510d4) | feat(track-card): absorb only verified track headers and prove ownership | [bob-cli-uc.2.1.3](bob-cli-uc.2.1.3.md) | 2026-12-04 09:36:31 EST |
| bob-plugins | [`bob-plugins@701e128`](https://github.com/bobs-org/bob-plugins/commit/701e128668a1598b3b760c2902f265dfa23e85dd) | docs(track-card): title-slot-only ownership with both fallback paths failing open | [bob-cli-uc.2.1](bob-cli-uc.2.1.md) | 2026-12-04 10:08:14 EST |
| bob-cli--plans | [`bob-cli--plans@a806eab`](https://github.com/bobs-org/bob-cli--plans/commit/a806eab2ae8697298150911486aa9b2d46fc86d2) | chore(plans): mark 202612/track\_card\_ownership done after closeout verification | [bob-cli-uc.2.1](bob-cli-uc.2.1.md) | 2026-12-04 10:18:32 EST |
| bob-plugins | [`bob-plugins@e96f881`](https://github.com/bobs-org/bob-plugins/commit/e96f8811fd08f67233935a433a2552e91bab3aad) | feat(track-card): implement card-head divider, dek, provenance and actions | [bob-cli-uc.3](bob-cli-uc.3.md) | 2026-12-04 10:54:54 EST |
| bob-plugins | [`bob-plugins@bd0b546`](https://github.com/bobs-org/bob-plugins/commit/bd0b546c3cb947c65f3c8a394c023e48d3cac0fc) | feat(track-card): polish cabinets and section styling | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 11:51:17 EST |
| bob-plugins | [`bob-plugins@5880025`](https://github.com/bobs-org/bob-plugins/commit/5880025446fc8051e3b55a479af489e2c2fb82d3) | fix(e2e): avoid duplicate nouns in track floor fixture | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 12:15:26 EST |
| bob-plugins | [`bob-plugins@2d01b20`](https://github.com/bobs-org/bob-plugins/commit/2d01b20340bd333aec806dfaccc77f56eaf72ac6) | fix(ledger): honor Track Card cabinet rule defaults | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 12:34:34 EST |
| bob-plugins | [`bob-plugins@e8fb1e6`](https://github.com/bobs-org/bob-plugins/commit/e8fb1e6215789bf27862ea108e5511315b83cfcf) | test(track-card): report floor runtime diagnostics | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 12:46:23 EST |
| bob-plugins | [`bob-plugins@ce4d752`](https://github.com/bobs-org/bob-plugins/commit/ce4d7528af7b4a974c47a743fe76f854baa14fca) | fix(track-card): resolve cabinet and reading regressions | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 14:56:36 EST |
| bob-cli | [`0af091a`](https://github.com/bobs-org/bob-cli/commit/0af091a405836f73a03d88c2b8305d3d94c2922a) | docs(memory): publish glossary split with cross-links | [bob-cli-uc.5](bob-cli-uc.5.md) | 2026-12-04 15:54:18 EST |
| bob-plugins | [`bob-plugins@9ff8e38`](https://github.com/bobs-org/bob-plugins/commit/9ff8e387ce68e2363c9b11be99a050c32d116dd1) | test(track-ui): add Obsidian track UI e2e acceptance suite and docs | [bob-cli-uc.5](bob-cli-uc.5.md) | 2026-12-04 15:54:44 EST |
| bob-cli | [`2c83b5b`](https://github.com/bobs-org/bob-cli/commit/2c83b5b72434ecbbb32d4a79836136c37ec5a11d) | docs(glossary): regenerate reference glossary for the Track Card split | [bob-cli-uc](README.md) | 2026-12-04 16:15:35 EST |
| bob-plugins | [`bob-plugins@cbbf8a3`](https://github.com/bobs-org/bob-plugins/commit/cbbf8a3939144c9d44a63a53497e69db7205ceb8) | feat(track-card): implement approved landing plan | [bob-cli-uc](README.md) | 2026-12-04 16:51:48 EST |
| bob-plugins | [`bob-plugins@062df60`](https://github.com/bobs-org/bob-plugins/commit/062df6083e774b71f0c30f238c2ca9137efd23ed) | test(track-card): fix singular fixture and floor probe | [bob-cli-uc](README.md) | 2026-12-04 17:55:56 EST |
| bob-cli--plans | [`bob-cli--plans@195e4db`](https://github.com/bobs-org/bob-cli--plans/commit/195e4db0950bdd9bd066e5733ba65abe38ee5812) | docs(plan): mark Track Card landing done | [bob-cli-uc](README.md) | 2026-12-04 17:56:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.5][1] | epic context | 1 |
| read-by | [agent:bob-cli-uc.land][2] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md

<!-- sase:referenced-by:end -->
