# Bead: bob-cli-tt — Callouts print as tinted, iconed, page-breakable boxes in ref PDFs

[Bead Pages](../README.md) / bob-cli-tt

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jj](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jj.md) · **Assignee:** `bob-cli-tt.land`
**Created:** 2026-12-03 11:32:05 EST · **Closed:** 2026-12-03 15:00:16 EST
**Plan:** [202612/pdf\_callouts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/pdf_callouts.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/pdf_callouts.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-u0][2] | Epic whose phase tt.2 (617149f80) changed the projected callout shape without refreshing these goldens |
| related | [bead:bob-cli-u1][3] | Closed epic introduced the callout test and helper in 4f48b769 |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/pdf_callouts.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u0/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u1/README.md

<!-- sase:links:end -->

## Description

Obsidian and GitHub callouts (`> [!type] Title`) print in every Markdown-born `bob ref create` PDF — generic Markdown, `-M` plain notes, and vault-note snapshots — as one consistent, beautiful box style that breaks cleanly across pages, keeps all content, and needs no new TeX packages on athena or the Mac.

## Notes

[2026-12-03T18:43:07Z · bob-cli-tt.land] FOLLOW-UP TRIAGE COMPLETE: Read every note on tt.1 (2 notes) and tt.2 (3 notes). tt.1 #1 and tt.2 #2 are one semantic duplicate of bob-cli-tf; added one +1 forwarding both proposing beads and independent current-source/blame evidence (07aef50cf). tt.2 #1 is caused by active epic bob-cli-ts.1 commit f8f88e6e, whose contract display-title/footer golden omits the serializer punctuation escapes; recorded DISCOVERED ISSUE on bob-cli-ts. Searches across task types, the full one-week task sweep, and active epic review found no separate golden task. Declined new tasks because the lint defect is already tracked and the golden belongs to its active causal epic. No other proposed follow-ups exist. tt.1 #2 and tt.2 #3 are implementation/verification notes reviewed against source and commits; they do not establish the remaining edge cases found in landing.

[2026-12-03T18:44:07Z · bob-cli-tt.land] LAND AUDIT at 617149f8: Reviewed epic notes, all five child notes, approved plan, selected GitHub semantics, three governing decisions, both epic commits 4f48b769 and 617149f8, and production Rust/Lua/TeX plus acceptance tests. No forbidden memory/version/changelog edits. Reviewed non-epic history since first epic commit (8ac1c663 album typography, 9cf8851d capture docs) and since epic creation (also d467a4c4 album model, f8f88e6e snapshot hardening); HEAD equals origin/master. Album macros and breakable embeds remain intact after shared-callout adoption; stale shared-header comments need cleanup. Remaining epic work: callouts.lua only demotes immediate Header children, so an inner ordinary BlockQuote header emits a real section (reproduced with pandoc). Snapshot obsidian.rs creates Block::Callout for every quoted block, so shared default titles add Note to ordinary quotes and linked markers are misclassified; preserve the pre-epic untyped quote treatment while recognizing true markers. Catalog passes disagree: current generic render filters report a code block under section 1 Outside, but current attach filters report the identical block under section 1.1 Inside when that heading is inside a callout (real-pandoc reports compared). A medium tale will fix these bounded gaps, rerun focused and production verification, and perform the entire epic closeout. No --epic-symbol entries currently; no symvision recipe; no parent_bead. Epic remains open until those gaps are fixed. No just check-full was run; no new full Rust gate run in this audit turn.

[2026-12-03T20:00:16Z · bob-cli-tt.land] Closeout tale implemented at 3eb3e17e base (fast-forwarded from 617149f8 audit; drift 3eb3e17e album editions + c37870e7 docs reviewed, no callout rep change needed). Fixed: (1) callouts.lua recursive heading normalization for nested quotes/lists/Divs/nested callouts with native catalog demotion; (2) snapshot Quote variant distinguishing plain/linked/code/emphasis quotes from typed callouts, linked-marker rejection, title-less defaulting, nested callout in quote, Div.quote BobRuled rendering; (3) catalog alignment: callouts first in attach record + snapshot profile, native structural filter, stale generic-only comments updated. Tests: 58 callout/quote/catalog tests pass, 2 full-render gallery/tall-snapshot pass, profile filter-order passes, attach 13 pass, album 18 pass (1 pre-existing index_by_subgroups fail on clean upstream), docs-check passes. just check fmt passes; 3 Clippy collapsible_if fail pre-existing in capture/pomodoro_close.rs + capture_language/clip_placement.rs (bob-cli-tf). Pre-existing goldens fail on clean HEAD and clean upstream: syntax-coverage, projects-catalog, contract escaping, pandoc_maps (bob-cli-ts owns contract escaping; no new task). No symvision recipe in justfile. No version/changelog/memory edits.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tt.1](bob-cli-tt.1.md) | Shared callout engine on the generic Markdown route | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tt.2](bob-cli-tt.2.md) | Vault-note snapshots adopt the shared callout renderer | ✓ closed | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tt: Callouts print as tinted, iconed, page-breakable boxes in ref PDFs [closed]"]
    n1["bob-cli-tt.1: Shared callout engine on the generic Markdown route [closed]"]
    n2["bob-cli-tt.2: Vault-note snapshots adopt the shared callout renderer [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.1/README.md) | [bob-cli-tt.1](bob-cli-tt.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.2/README.md) | [bob-cli-tt.2](bob-cli-tt.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tt.land.md) | [bob-cli-tt](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4f48b76`](https://github.com/bobs-org/bob-cli/commit/4f48b76932c331843aa2e67c9da4bd3f79e20709) | feat(highlights): render GitHub callouts in ref PDF and HTML output | [bob-cli-tt.1](bob-cli-tt.1.md) | 2026-12-03 12:45:29 EST |
| bob-cli | [`617149f`](https://github.com/bobs-org/bob-cli/commit/617149f805e2b5974b014170ee63e407a07920a6) | feat(ref): route snapshot callouts through shared renderer | [bob-cli-tt.2](bob-cli-tt.2.md) | 2026-12-03 13:36:06 EST |
| bob-cli | [`768d741`](https://github.com/bobs-org/bob-cli/commit/768d7412962c2e29a2cdf04c804d5d480a79a357) | feat(ref): normalize callout headings, separate plain quotes, align catalogs | [bob-cli-tt](README.md) | 2026-12-03 15:02:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tt.1][1] | epic scope | 1 |
| read-by | [agent:bob-cli-tu.land][2] | Determine whether the new callout flake is still owned by an active epic | 1 |
| read-by | [agent:bob-cli-tv.land][3] | Read tt land note about pre-existing goldens | 3 |
| read-by | [agent:bob-cli-uj.land][4] | Check whether pandoc alerts epic is active | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.land/README.md

<!-- sase:referenced-by:end -->
