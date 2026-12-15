# Bead: bob-cli-we.1 — Refuse task items on prose routes

[Bead Pages](../README.md) / [bob-cli-we](README.md) / bob-cli-we.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8u.plan` · **Assignee:** `bob-cli-we.1` · **Size:** small
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-09 15:57:57 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

## Description

prose-refusal: bob-cli fix(capture)! adding a prose_holds_no_tasks refusal that mirrors the album and root task-home refusals and teaches @<prose>#section; gated by prose_refusal.

## Notes

[2026-12-09T20:57:41Z · bob-cli-we.1] PROPOSED FOLLOW-UP: just docs-check generated drift in docs/reference/glossary.md reproduces on clean master; prior notes on bob-cli-w0.6 and bob-cli-v5.7 already track it.

[2026-12-09T20:57:57Z · bob-cli-we.1] Verified: capture refuses task items on prose (and legacy article) routes with prose_holds_no_tasks for leading, trailing, @, and --route; dry-run and capture-parse share the code and teach @stem#section; section bullets still write; project routes still capture tasks. 8 CLI tests in capture::prose_home plus 21 capture::sections tests passed. No --epic-symbol leftovers.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.1/README.md) | [bob-cli-we.1](bob-cli-we.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`32c1ddc`](https://github.com/bobs-org/bob-cli/commit/32c1ddc3b73e3b1a5011c2390c08477b5cc11efc) | fix(capture)!: refuse task items on prose routes | [bob-cli-we.1](bob-cli-we.1.md) | 2026-12-09 15:59:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-we.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md

<!-- sase:referenced-by:end -->
