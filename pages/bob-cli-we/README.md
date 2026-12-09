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

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md

<!-- sase:links:end -->

## Description

With capture.route_scopes configured, typing @<digit> in a capture route slot opens a route menu filtered to one note kind (album, notebook, or prose). With capture.route_scope_expand set to unique, a provably unique word-boundary query expands at once, so @1z, @1sa, and .1z all become @sase_blog_zettel/ with the record menu open. Unconfigured vaults behave exactly as before, an unresolved scope token never creates a note, and prose routes refuse task items.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-we.1](bob-cli-we.1.md) | Refuse task items on prose routes | ✓ closed | small | 2026-12-09 | 1 | 1 |
| [bob-cli-we.2](bob-cli-we.2.md) | Route-scope config, parse span, and unresolved-scope refusal | ◐ in_progress | medium | 2026-12-09 | 1 | 2 |
| [bob-cli-we.3](bob-cli-we.3.md) | Scoped route candidates in capture-complete | ◐ in_progress | medium | 2026-12-09 | 1 | 0 |
| [bob-cli-we.4](bob-cli-we.4.md) | Rule-B unique route-scope auto-apply | ◐ in_progress | medium | 2026-12-09 | 1 | 0 |
| [bob-cli-we.5](bob-cli-we.5.md) | Mac defers scoped routes to bob and presents scoped menus | ◐ in_progress | medium | 2026-12-09 | 1 | 0 |
| [bob-cli-we.6](bob-cli-we.6.md) | Mac applies route-scope expansions | ◐ in_progress | medium | 2026-12-09 | 1 | 0 |
| [bob-cli-we.7](bob-cli-we.7.md) | Enable route scopes in Bryan's bob config | ◐ in_progress | small | 2026-12-09 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-we: Digit route scopes for capture completion (@1 albums, @2 notebooks, @3 prose) [in_progress]"]
    n1["bob-cli-we.1: Refuse task items on prose routes [closed]"]
    n2["bob-cli-we.2: Route-scope config, parse span, and unresolved-scope refusal [in_progress]"]
    n3["bob-cli-we.3: Scoped route candidates in capture-complete [in_progress]"]
    n4["bob-cli-we.4: Rule-B unique route-scope auto-apply [in_progress]"]
    n5["bob-cli-we.5: Mac defers scoped routes to bob and presents scoped menus [in_progress]"]
    n6["bob-cli-we.6: Mac applies route-scope expansions [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-we.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-we.2.md) | [bob-cli-we.2](bob-cli-we.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-we.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.3/README.md) | [bob-cli-we.3](bob-cli-we.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-we.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.4/README.md) | [bob-cli-we.4](bob-cli-we.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-we.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.5/README.md) | [bob-cli-we.5](bob-cli-we.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-we.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.6/README.md) | [bob-cli-we.6](bob-cli-we.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-we.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.7/README.md) | [bob-cli-we.7](bob-cli-we.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-we.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.land/README.md) | [bob-cli-we](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`32c1ddc`](https://github.com/bobs-org/bob-cli/commit/32c1ddc3b73e3b1a5011c2390c08477b5cc11efc) | fix(capture)!: refuse task items on prose routes | [bob-cli-we.1](bob-cli-we.1.md) | 2026-12-09 15:59:46 EST |
| bob-cli | [`2aec368`](https://github.com/bobs-org/bob-cli/commit/2aec368bf4d038f13f4a280cfe0c62cce0776206) | feat(capture)!: add configured route-scope parsing | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 16:14:57 EST |
| bob-cli | [`91b45e4`](https://github.com/bobs-org/bob-cli/commit/91b45e46d14790b09147f8c46e822a91761e37c9) | fix(capture): restore route-scope compilation | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 16:41:20 EST |
