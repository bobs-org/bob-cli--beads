# Bead: bob-cli-11x.2 — Born-together correctness and graph caching

[Bead Pages](../README.md) / [bob-cli-11x](README.md) / bob-cli-11x.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.2` · **Size:** medium
**Created:** 2026-12-21 08:39:34 EST · **Closed:** 2026-12-21 08:54:31 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-12j][1] | That phase cached the vault snapshot per capture; this bug is the rescan that remains for each edge |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12j/README.md

<!-- sase:links:end -->

## Description

born-together: make three fixes that need no new grammar. Newborn tasks are never fresh-stamped by * or dependency drops. Earlier preview cards show the settled end-of-batch state. DependencyGraph reads the vault once per capture, not once per dependency item.

## Notes

[2026-12-21T13:54:31Z · bob-cli-11x.2] Implemented newborn freshness guards, final-state dependency previews, and a cached per-capture vault snapshot for dependency graph builds. Added the accepted same-capture decision strand. Verified cargo fmt --all -- --check, git diff --check, cargo check --all-targets, memory init/read; no epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-11x.4](bob-cli-11x.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.2/README.md) | [bob-cli-11x.2](bob-cli-11x.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c3725ff`](https://github.com/bobs-org/bob-cli/commit/c3725ff3d95e9ff334f655c4475e779476d210b4) | fix(capture): settle same-capture dependency state | [bob-cli-11x.2](bob-cli-11x.2.md) | 2026-12-21 08:55:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.2][1] | Need the phase scope, design file, and prior notes before continuing assigned work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.2/README.md

<!-- sase:referenced-by:end -->
