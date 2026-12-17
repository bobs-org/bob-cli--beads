# Bead: bob-cli-10a.4 — Carry linked files into \_generated/ref-files

[Bead Pages](../README.md) / [bob-cli-10a](README.md) / bob-cli-10a.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.4` · **Size:** medium
**Created:** 2026-12-16 16:03:07 EST · **Closed:** 2026-12-16 23:01:07 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

## Description

carry: rung 5 write-once copies of linked outside-vault files plus one hop of images, under attachment guards, in the source store's lifecycle and intake commit.

## Notes

[2026-12-17T03:47:32Z · bob-cli-10a.4] PROPOSED FOLLOW-UP: Reduce docs/reference/plugins/task-status-cycler.md below its 6,000-word budget — clean-base just docs-check reproduces the same 6,044-word budget error.

[2026-12-17T04:01:07Z · bob-cli-10a.4] Implemented linked-file carry into _generated/ref-files with write-once installs, one-hop image copying, carry-aware PDF/overwrite transactions, catalog and intake commit tracking, gate support, and docs. Verified cargo check, cargo fmt --all -- --check, git diff --check, and focused tests (14 local-links, 16 carry-filtered, 1 intake-manifest; all passed). just docs-check fails identically on clean base because task-status-cycler.md exceeds its 6,000-word budget; recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [bob-cli-10a.3](bob-cli-10a.3.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-10a.5](bob-cli-10a.5.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.4/README.md) | [bob-cli-10a.4](bob-cli-10a.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`fce3c56`](https://github.com/bobs-org/bob-cli/commit/fce3c56bfdc7f0f0aa2142070b12181c3a2e8b0a) | feat(highlights): carry linked files into reference storage | [bob-cli-10a.4](bob-cli-10a.4.md) | 2026-12-16 23:02:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.4][1] | Need the phase scope, design file, epic decisions, and prior work notes before completing assigned phase | 2 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-10a.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md

<!-- sase:referenced-by:end -->
