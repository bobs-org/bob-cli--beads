# Bead: bob-cli-s3.1 — One directive registry and the three latent \`%\` bugs

[Bead Pages](../README.md) / [bob-cli-s3](README.md) / bob-cli-s3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.6t.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.6t.linker.w0.md) · **Assignee:** `bob-cli-s3.1` · **Size:** small
**Created:** 2026-11-29 14:26:42 EST · **Closed:** 2026-11-29 15:34:15 EST
**Plan:** [202611/capture\_percent\_task\_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)

## Description

groundwork: add the single `%` directive registry every later phase extends, and fix the resolver mislabel, the SeenMarkers collision, and the hardcoded directive lists, with no grammar change.

## Notes

[2026-11-29T20:34:15Z · bob-cli-s3.1] Implemented the shared ordered directive registry for current item directives and wired token classification, directive help copy, duplicate labels, completion rows, and record-route probing through it. Fixed malformed second-marker diagnostics and per-kind editor duplicate tracking while preserving record claims and reserving task-scope markers as line-owned. Verified with cargo fmt, git diff --check, and just check (Clippy and full workspace tests passed); epic-symbols reported no remaining entries.

## Dependencies

- **Blocks:** [bob-cli-s3.2](bob-cli-s3.2.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s3.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.1/README.md) | [bob-cli-s3.1](bob-cli-s3.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4757d50`](https://github.com/bobs-org/bob-cli/commit/4757d5084eaed3845e1986939c58c34f35203364) | feat(capture): centralize capture directive registry | [bob-cli-s3.1](bob-cli-s3.1.md) | 2026-11-29 15:35:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s0.land--3][1] | Review the upstream capture directive registry phase while checking item-start alias integration | 1 |
| read-by | [agent:bob-cli-s3.1][2] | Need the phase scope, prior notes, design file, and governing decisions before completing the assigned phase | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.1/README.md

<!-- sase:referenced-by:end -->
