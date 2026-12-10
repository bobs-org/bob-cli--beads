# Bead: bob-cli-we — Digit route scopes for capture completion (@1 albums, @2 notebooks, @3 prose)

[Bead Pages](../README.md) / bob-cli-we

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8u.plan.md) · **Assignee:** `bob-cli-we.land`
**Created:** 2026-12-09 15:39:00 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_digit_route_scopes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md

<!-- sase:links:end -->

## Description

With capture.route_scopes configured, typing @<digit> in a capture route slot opens a route menu filtered to one note kind (album, notebook, or prose). With capture.route_scope_expand set to unique, a provably unique word-boundary query expands at once, so @1z, @1sa, and .1z all become @sase_blog_zettel/ with the record menu open. Unconfigured vaults behave exactly as before, an unresolved scope token never creates a note, and prose routes refuse task items.

## Notes

[2026-12-09T22:19:25Z · 1lr--7] DISCOVERED ISSUE: On bob-cli HEAD d549bd37, just docs-check fails its reference word-budget lint: docs/reference/configuration.md is 6031/6000 words and docs/reference/json-outputs.md is 6042/6000. The active route-scope phases own configuration and capture-complete JSON documentation; review the generated/content additions against the cap before landing. Captured output: file:explicit:65271245ce7e369e78b3922c. The json-outputs overage was independently attached post-close to bob-cli-s2.

[2026-12-09T23:26:58Z · bob-cli-wa.2.1.land] DISCOVERED ISSUE: just docs-check fails at lint on bob-cli master b0a191f8: docs/reference/configuration.md 6031/6000 and docs/reference/json-outputs.md 6042/6000 words (reference/ cap). bob_docs.markdown.count_words shows 2aec368b (feat(capture)!: add configured route-scope parsing, SASE_BEAD bob-cli-we.2) moved configuration.md 5981->6031 and json-outputs.md 5997->6042; later commits left both unchanged. Found by the bob-cli-wa.2.1 land agent (its own docs edits touch neither page). json-outputs.md is also tracked by task bob-cli-s2 (+1 recorded); configuration.md has no task bead.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-we.1](bob-cli-we.1.md) | Refuse task items on prose routes | ✓ closed | small | 2026-12-09 | 1 | 1 |
| [bob-cli-we.2](bob-cli-we.2.md) | Route-scope config, parse span, and unresolved-scope refusal | ✓ closed | medium | 2026-12-09 | 1 | 9 |
| [bob-cli-we.3](bob-cli-we.3.md) | Scoped route candidates in capture-complete | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.4](bob-cli-we.4.md) | Rule-B unique route-scope auto-apply | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.5](bob-cli-we.5.md) | Mac defers scoped routes to bob and presents scoped menus | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.6](bob-cli-we.6.md) | Mac applies route-scope expansions | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-we.7](bob-cli-we.7.md) | Enable route scopes in Bryan's bob config | ◐ in_progress | small | 2026-12-09 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-we: Digit route scopes for capture completion (@1 albums, @2 notebooks, @3 prose) [in_progress]"]
    n1["bob-cli-we.1: Refuse task items on prose routes [closed]"]
    n2["bob-cli-we.2: Route-scope config, parse span, and unresolved-scope refusal [closed]"]
    n3["bob-cli-we.3: Scoped route candidates in capture-complete [closed]"]
    n4["bob-cli-we.4: Rule-B unique route-scope auto-apply [closed]"]
    n5["bob-cli-we.5: Mac defers scoped routes to bob and presents scoped menus [closed]"]
    n6["bob-cli-we.6: Mac applies route-scope expansions [closed]"]
    n7["bob-cli-we.7: Enable route scopes in Bryan's bob config [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-we.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.7/README.md) | [bob-cli-we.7](bob-cli-we.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-we.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.land/README.md) | [bob-cli-we](README.md) | 0 |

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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1lr--7][1] | Verify the discovered docs budget evidence was recorded on the active route-scope epic | 2 |
| read-by | [agent:research.8w.cdx][2] | Research completed capture foundation and parallel annotation-routing epic | 1 |
| read-by | [agent:research.8w.cld][3] | Understand the capture type filter epic that the new @4-@7 filters build on | 1 |
| read-by | [agent:research.8w.final][4] | Verify live phase states of the we epic to resolve researcher disagreements on parallelism | 1 |
| read-by | [agent:research.8w.grk][5] | Need we epic status, phases, and design for extending digit route scopes to @4-@7 | 1 |
| read-by | [agent:research.8w.mus][6] | Research capture type filters @4-@7 building on we functionality | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.1lr.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.grk/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.mus/README.md

<!-- sase:referenced-by:end -->
