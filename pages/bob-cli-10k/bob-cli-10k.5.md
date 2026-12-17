# Bead: bob-cli-10k.5 — Render the page-one credit and preserve authored link positions

[Bead Pages](../README.md) / [bob-cli-10k](README.md) / bob-cli-10k.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.5` · **Size:** medium
**Created:** 2026-12-17 10:21:31 EST · **Closed:** 2026-12-17 15:03:50 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

## Description

pdf: Use the resolved pair in both Markdown render paths. Verify real PDFs and catalog fallback.

## Notes

[2026-12-17T20:03:50Z · bob-cli-10k.5] Rendered the page-one linked producer pill in eligible Markdown PDFs; catalog excludes only the tagged generated annotation while preserving authored links. Focused PDF regression tests (4 passed), just docs-check, rustfmt, and git diff --check passed. Full just check did not finish: its Clippy lib-test process received SIGTERM after the useless-format finding was fixed.

## Dependencies

- **Depends on:** [bob-cli-10k.3](bob-cli-10k.3.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-10k.6](bob-cli-10k.6.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.5/README.md) | [bob-cli-10k.5](bob-cli-10k.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`81c0336`](https://github.com/bobs-org/bob-cli/commit/81c03362722be26304e5b2f04d50ca292b8df957) | feat(highlights): render linked page-one agent credits | [bob-cli-10k.5](bob-cli-10k.5.md) | 2026-12-17 15:05:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.5][1] | Need the phase scope, prior work notes, and design file before continuing. | 1 |
| read-by | [agent:bob-cli-10k.7][2] | Review completed earlier phases and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->
