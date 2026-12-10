# Bead: bob-cli-we — Digit route scopes for capture completion (@1 albums, @2 notebooks, @3 prose)

[Bead Pages](../README.md) / bob-cli-we

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8u.plan.md) · **Assignee:** `bob-cli-we.land`
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-10 13:45:28 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_digit_route_scopes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md

<!-- sase:links:end -->

## Description

With capture.route_scopes configured, typing @<digit> in a capture route slot opens a route menu filtered to one note kind (album, notebook, or prose). With capture.route_scope_expand set to unique, a provably unique word-boundary query expands at once, so @1z, @1sa, and .1z all become @sase_blog_zettel/ with the record menu open. Unconfigured vaults behave exactly as before, an unresolved scope token never creates a note, and prose routes refuse task items.

## Notes

[2026-12-09T22:19:25Z · 1lr--7] DISCOVERED ISSUE: On bob-cli HEAD d549bd37, just docs-check fails its reference word-budget lint: docs/reference/configuration.md is 6031/6000 words and docs/reference/json-outputs.md is 6042/6000. The active route-scope phases own configuration and capture-complete JSON documentation; review the generated/content additions against the cap before landing. Captured output: file:explicit:65271245ce7e369e78b3922c. The json-outputs overage was independently attached post-close to bob-cli-s2.

[2026-12-09T23:26:58Z · bob-cli-wa.2.1.land] DISCOVERED ISSUE: just docs-check fails at lint on bob-cli master b0a191f8: docs/reference/configuration.md 6031/6000 and docs/reference/json-outputs.md 6042/6000 words (reference/ cap). bob_docs.markdown.count_words shows 2aec368b (feat(capture)!: add configured route-scope parsing, SASE_BEAD bob-cli-we.2) moved configuration.md 5981->6031 and json-outputs.md 5997->6042; later commits left both unchanged. Found by the bob-cli-wa.2.1 land agent (its own docs edits touch neither page). json-outputs.md is also tracked by task bob-cli-s2 (+1 recorded); configuration.md has no task bead.

[2026-12-10T18:45:28Z · bob-cli-we.land] LANDED (bob-cli-we.land). I verified all seven phases against source, commits, and live behavior on bob-cli master 2687e202, bob-mac-capture 21a9d9b1, and chezmoi.

VERIFY
- prose-refusal (32c1ddc3, d549bd37): `prose_holds_no_tasks` refuses task items on prose and legacy article routes in leading and trailing positions, and teaches `@<stem>#section`. capture-parse shows the same diagnostic. Section bullets still write. Decision prose_refusal=yes is honored.
- scope-grammar (2aec368b plus fixups 91b45e46, d0ebd4c5, 4fa4c4c7, f22e3139, 7e1b3b68, 8fa3a802, 629b409e, ea5fe820, aaaf04e8): `load_route_scopes_config` warns and skips bad entries, accepts digits 1-9 only, and drops duplicate digits. It is threaded through EditorParseOptions. The lexer only looks at an item's first and last tokens and only in ordinary local route slots (`@10`, `@2024`, `@@`, glued, and quoted forms are excluded). The `route_scope` span carries `needs: [route]`. `capture` and `--dry-run` refuse with `route_scope_unresolved` and write nothing, template rows included. The grammar revision went to 46; bob now reports 48 after the later wa bumps, and the Mac gate is `>= 46`.
- scope-menus (983b5134): album, notebook, and prose domains come from the warm completion scan. Ranking is exact, prefix, segment, then substring, with `match_kind`. Album rows insert `dir/` with no space and continue to the record menu. Prose rows insert `stem#` and continue to the section menu (prose_continuation=section is honored). The additive `route_scope` object and an empty state are present.
- scope-expand (91f1a2dd): rule B is checked for uniqueness over the full domain before truncation. An A8 destination proof replaces the mode check, with peel, no lead, and per-row accelerators. Overtype was notebook-only (overtype=notebook honored). Sibling bob-cli-wm.2 (db436aa3) has since widened it to the "row has no continuation" check that bob-cli-wm.1 asked for on we.4 and we.6. The memory edits the decisions allowed are in place: decisions:route-scopes-expand-unique-word-boundary-matches is new, capture-expands-unique-type-prefixes is superseded-in-part, glossary:route-scope is new, and glossary:capture-alias has the `.1z` line.
- mac-scope-menus (bob-mac-capture ccf7b47d) and mac-scope-expand (21a9d9b1): route_scope spans are deferred to bob. The scoped header, empty state, prose badge, grammar gate 46, expansion allowlist (route context plus route_scope), absorbableOvertype for rows with no continuation, and accelerator underline are all there. Exact-SHA CI run 48608382077 on 21a9d9b1: all 56 RouteScope test cases passed. The only failures were 2 pre-existing CaptureRecordPanelTests task-picker tests, which belong to active epic bob-cli-wc.8.5 (noted there).
- chezmoi-config: `capture.route_scopes {1: album, 2: notebook, 3: prose}` and `route_scope_expand: unique` are in home/dot_config/bob/config.yml and deployed to ~/.config/bob/config.yml. Keys 4-7 were not pre-added, as wm.1 asked.
- Live smoke with installed bob and the deployed config matches the plan's worked examples: `@1` gives 8 album rows and does not fire; `@1z` and `@1sa` propose `sase_blog_zettel/` (peel `1` and `1s`, overtype null); `@1s` gives a menu; `@10` stays unscoped; `@2py` proposes python with overtype "thon"; `@2vim` gives a menu (vim, vim_plugins, nvim_plugins); `@3s` proposes `sase_blog_contents#`; a pasted `.1z` stays literal; `bob capture --dry-run '@1sa test'` exits 2 with the album-scope message. Unconfigured-vault tests exist (`unset_route_scopes_preserve_the_existing_editor_parse`, `unconfigured_digit_keeps_unscoped_ranking`).
- just check on 2687e202: exit 0, all 51 test binaries pass, no failures. just docs-check: passed. Epic notes #1 and #2 (configuration.md and json-outputs.md over the word budget after 2aec368b) are resolved: f22e3139 and 7e1b3b68 brought both pages back under the cap, and docs-check is green.
- `sase bead epic-symbols bob-cli-we`: none. bob-cli has no `just symvision` recipe.

INTEGRATE
I reviewed every commit since 32c1ddc3 that is not part of this epic. 7c020306 (configured type accelerators) is a separate rule with a separate decision record; both use the row `accelerator` field without conflict. The ca81cbe2 trailing-space fix for item-leading record rows predates the epic, and scoped album rows deliberately keep their own `dir/` continuation (no duplication). The wa grammar bumps to 47 and 48 pass the Mac `>= 46` gate. The wm.1, wm.2, and wm.3 work (2459b827, db436aa3, b6d4d437) builds on this epic's types and proof. The record, books, and highlights commits do not overlap. No code changes were needed. Ready task bob-cli-wd (research.8u's report that capture writes #task lines into prose notes) is exactly the bug we.1 fixed. I re-verified on the live vault that it no longer reproduces and closed it as superseded by bob-cli-we.1.

FOLLOW-UP TRIAGE (every PROPOSED FOLLOW-UP note)
- we.3 #1, we.4 #3, we.5 #2, we.6 #2 (Mac-measured latency for the scoped lanes; the plan lists this as not in the epic): filed task bob-cli-wr (feature, small), linked related to bob-cli-tq and bob-cli-wm.
- we.4 #2 (a lone `@notebook` header reports `notebook_holds_no_tasks`; still reproduces): filed bob-cli-ws (bug, medium).
- we.5 #3 and we.6 #3 (Mac capture-panel.md 5996/6000 and keyboard.md 5997/6000 words): filed bob-cli-wt (feature, small), linked related to bob-cli-jz and bob-cli-rs.
- we.6 #4 (a fast `.1z` typed before the item-start alias reply stays literal; the existing alias never holds input, so this predates the epic): filed bob-cli-wu (feature, medium).
- we.7 #2 (apollo chezmoi source is 4 commits behind and `~/.claude/settings.json` shows MM; still true): filed bob-cli-wv (bug, small).
- we.5 #1 and we.6 #5 (Mac record test CI failures): added a DISCOVERED ISSUE note to active epic bob-cli-wc.8.5, which already records these tests as its own unfinished work. No task filed.
- we.7 #3 (other hosts need a bob reinstall before rule-B works): added a DISCOVERED ISSUE note to bob-cli-wm for its per-host probe (wm.5). No task filed.
- Declined, already fixed: we.1 #1 (glossary.md drift in generated docs; docs-check is green on 2687e202) and we.3 #3 (the ref_library book_rename CLI test was fixed by 83c1d05c; just check is green).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-we.1](bob-cli-we.1.md) | Refuse task items on prose routes | ✓ closed | small | 2026-12-09 | 1 | 1 |
| [bob-cli-we.2](bob-cli-we.2.md) | Route-scope config, parse span, and unresolved-scope refusal | ✓ closed | medium | 2026-12-09 | 1 | 9 |
| [bob-cli-we.3](bob-cli-we.3.md) | Scoped route candidates in capture-complete | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.4](bob-cli-we.4.md) | Rule-B unique route-scope auto-apply | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.5](bob-cli-we.5.md) | Mac defers scoped routes to bob and presents scoped menus | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.6](bob-cli-we.6.md) | Mac applies route-scope expansions | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.7](bob-cli-we.7.md) | Enable route scopes in Bryan's bob config | ✓ closed | small | 2026-12-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-we: Digit route scopes for capture completion (@1 albums, @2 notebooks, @3 prose) [closed]"]
    n1["bob-cli-we.1: Refuse task items on prose routes [closed]"]
    n2["bob-cli-we.2: Route-scope config, parse span, and unresolved-scope refusal [closed]"]
    n3["bob-cli-we.3: Scoped route candidates in capture-complete [closed]"]
    n4["bob-cli-we.4: Rule-B unique route-scope auto-apply [closed]"]
    n5["bob-cli-we.5: Mac defers scoped routes to bob and presents scoped menus [closed]"]
    n6["bob-cli-we.6: Mac applies route-scope expansions [closed]"]
    n7["bob-cli-we.7: Enable route scopes in Bryan's bob config [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.1/README.md) | [bob-cli-we.1](bob-cli-we.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-we.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-we.2.md) | [bob-cli-we.2](bob-cli-we.2.md) | 9 |
| [bbugyi200.apollo.bob-cli-we.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.3/README.md) | [bob-cli-we.3](bob-cli-we.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-we.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.4/README.md) | [bob-cli-we.4](bob-cli-we.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-we.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.5/README.md) | [bob-cli-we.5](bob-cli-we.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-we.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.6/README.md) | [bob-cli-we.6](bob-cli-we.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-we.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.7/README.md) | [bob-cli-we.7](bob-cli-we.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-we.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.land/README.md) | [bob-cli-we](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`32c1ddc`](https://github.com/bobs-org/bob-cli/commit/32c1ddc3b73e3b1a5011c2390c08477b5cc11efc) | fix(capture)!: refuse task items on prose routes | [bob-cli-we.1](bob-cli-we.1.md) | 2026-12-09 15:59:46 EST |
| bob-cli | [`2aec368`](https://github.com/bobs-org/bob-cli/commit/2aec368bf4d038f13f4a280cfe0c62cce0776206) | feat(capture)!: add configured route-scope parsing | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 16:14:57 EST |
| bob-cli | [`91b45e4`](https://github.com/bobs-org/bob-cli/commit/91b45e46d14790b09147f8c46e822a91761e37c9) | fix(capture): restore route-scope compilation | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 16:41:20 EST |
| bob-cli | [`f22e313`](https://github.com/bobs-org/bob-cli/commit/f22e313950e6f7698c89b306026d21bab43852dc) | docs(capture): fit route-scope references within budget | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 18:23:39 EST |
| bob-cli | [`4fa4c4c`](https://github.com/bobs-org/bob-cli/commit/4fa4c4c70ee82f8081cd7e6b924580e398a8daf5) | perf(capture): skip redundant route-scope parsing | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 19:02:54 EST |
| bob-cli | [`7e1b3b6`](https://github.com/bobs-org/bob-cli/commit/7e1b3b686ee1a730c00561b2e4cee659df932d25) | docs(json): fit outputs reference word cap | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 19:25:59 EST |
| bob-cli | [`8fa3a80`](https://github.com/bobs-org/bob-cli/commit/8fa3a8027ac1af391b3d9c6c4bb8eff1b7cd821f) | docs(search): align smoke query with capture example | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 19:48:28 EST |
| bob-cli | [`629b409`](https://github.com/bobs-org/bob-cli/commit/629b409e30f732e5dfc746795c45f441a825a22f) | docs(capture): align route token search coverage | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 20:10:29 EST |
| bob-cli | [`ea5fe82`](https://github.com/bobs-org/bob-cli/commit/ea5fe820783f6f2e176514eee0af98be067193bb) | test(capture): expect current route scope grammar | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 20:35:09 EST |
| bob-cli | [`aaaf04e`](https://github.com/bobs-org/bob-cli/commit/aaaf04e8f6067654b5c82ae75e264c895b592a91) | docs(scope): sync route-scope JSON output references | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 21:07:33 EST |
| bob-cli | [`983b513`](https://github.com/bobs-org/bob-cli/commit/983b51340c0c3fb1dacaf095f7d7e2dc84780661) | feat(capture): offer scoped album, notebook, and prose route menus | [bob-cli-we.3](bob-cli-we.3.md) | 2026-12-10 07:58:56 EST |
| bob-mac-capture | [`bob-mac-capture@ccf7b47`](https://github.com/bobs-org/bob-mac-capture/commit/ccf7b47d5b089d0dcd8d3691353965c15fdc0955) | feat(capture): defer route scopes to Bob and present scoped menus | [bob-cli-we.5](bob-cli-we.5.md) | 2026-12-10 09:14:29 EST |
| bob-cli | [`91f1a2d`](https://github.com/bobs-org/bob-cli/commit/91f1a2dd048881bc5c21be7f12ad443d04e41303) | feat(capture): auto-apply unique route-scope matches | [bob-cli-we.4](bob-cli-we.4.md) | 2026-12-10 09:57:05 EST |
| bob-mac-capture | [`bob-mac-capture@21a9d9b`](https://github.com/bobs-org/bob-mac-capture/commit/21a9d9b161c60ae35ea2883cc14cb38fc00b7427) | feat(capture): apply route-scope expansions | [bob-cli-we.6](bob-cli-we.6.md) | 2026-12-10 12:47:11 EST |
| chezmoi | [`chezmoi@9b11eb4`](https://github.com/bbugyi200/dotfiles/commit/9b11eb4c20b9d9ebb45143a562dffaed2f7510d8) | feat(bob-config): enable @1 album, @2 notebook, @3 prose route scopes | [bob-cli-we.7](bob-cli-we.7.md) | 2026-12-10 13:01:09 EST |
| bob-cli--plans | [`bob-cli--plans@cc373be`](https://github.com/bobs-org/bob-cli--plans/commit/cc373be9b87e2a50ba6bec01b875cb3438003200) | docs(plans): mark capture digit route scopes epic done | [bob-cli-we](README.md) | 2026-12-10 13:46:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1lr--7][1] | Verify the discovered docs budget evidence was recorded on the active route-scope epic | 2 |
| read-by | [agent:bob-cli-we.6][2] | Check epic notes for wire contract revisions | 1 |
| read-by | [agent:research.8w.cdx][3] | Research completed capture foundation and parallel annotation-routing epic | 1 |
| read-by | [agent:research.8w.cld][4] | Understand the capture type filter epic that the new @4-@7 filters build on | 1 |
| read-by | [agent:research.8w.final][5] | Verify live phase states of the we epic to resolve researcher disagreements on parallelism | 1 |
| read-by | [agent:research.8w.grk][6] | Need we epic status, phases, and design for extending digit route scopes to @4-@7 | 1 |
| read-by | [agent:research.8w.mus][7] | Research capture type filters @4-@7 building on we functionality | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.1lr.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.mus/README.md

<!-- sase:referenced-by:end -->
