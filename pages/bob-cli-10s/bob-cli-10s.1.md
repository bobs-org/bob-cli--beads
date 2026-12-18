# Bead: bob-cli-10s.1 — Build portable RefsCore link-hints engine and Linux test suite

[Bead Pages](../README.md) / [bob-cli-10s](README.md) / bob-cli-10s.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.1` · **Size:** medium
**Created:** 2026-12-18 07:58:15 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Description

core-engine: implement the OS-independent Highlights link-hints coding, cropBox/rotation projection, URL hygiene, wrap coalescing, 2D collision layout, session state machine, and burst-toast model in bob-mac-capture's RefsCore with exhaustive Linux-runnable tests.

## Dependencies

- **Blocks:** [bob-cli-10s.3](bob-cli-10s.3.md) ◐ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10s.4](bob-cli-10s.4.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.1.md) | [bob-cli-10s.1](bob-cli-10s.1.md) | 6 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@c51f289`](https://github.com/bobs-org/bob-mac-capture/commit/c51f2893ff783d9e0b85d29a13e4907e05faf528) | feat(refs): add portable Highlights link hints engine | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:15:07 EST |
| bob-mac-capture | [`bob-mac-capture@1ef17c8`](https://github.com/bobs-org/bob-mac-capture/commit/1ef17c823cc66ddc92cfc6b432d82c246e9f6c64) | test(refs): correct Highlights link hint expectations | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:26:45 EST |
| bob-mac-capture | [`bob-mac-capture@5d659a7`](https://github.com/bobs-org/bob-mac-capture/commit/5d659a7b48088e73f22d7dc40d29bdc8df8640da) | test(refs): correct reset-mode hint count | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:35:40 EST |
| bob-mac-capture | [`bob-mac-capture@5b15439`](https://github.com/bobs-org/bob-mac-capture/commit/5b154396f2b939c34273796d7820bb1c8e5da1f7) | fix(refs): keep toast helper within internal API | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:54:05 EST |
| bob-mac-capture | [`bob-mac-capture@d9d8b0e`](https://github.com/bobs-org/bob-mac-capture/commit/d9d8b0e065d8aca2ab020a04b3dbe907a9c44f2f) | test: retire capture alias tip on submit | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 09:35:17 EST |
| bob-mac-capture | [`bob-mac-capture@a9551d7`](https://github.com/bobs-org/bob-mac-capture/commit/a9551d7d712a8d550fd749df5a138c79002d3c74) | test: stabilize item-start alias tip ordering | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 10:15:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10s.1--1][1] | Need phase scope, prior notes, and final verification requirements | 1 |
| read-by | [agent:bob-cli-10s.1--2][1] | Check assigned scope and child entries before resolving after verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.1.md

<!-- sase:referenced-by:end -->
