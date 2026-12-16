# Bead: bob-cli-106.1 — bob tags catalog report and capture placement doc fix

[Bead Pages](../README.md) / [bob-cli-106](README.md) / bob-cli-106.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.1` · **Size:** medium
**Created:** 2026-12-16 12:30:30 EST · **Closed:** 2026-12-16 13:35:07 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

## Description

tags-catalog-cli: Add a read-only top-level `bob tags` command (bare runs `list`). It renders text and schema_version 1 JSON from capture's own catalog loader and shares capture-complete's accelerator function. Also fix the docs/capture.md sentence on tag placement.

## Notes

[2026-12-16T18:35:07Z · bob-cli-106.1] Verified bob tags (bare = list) text/json from load_task_tags_config; builtin JSON snapshot (schema 1, no ok, hue violet, on accelerator null); BOB_CONFIG_FILE matrix (missing/null/empty/malformed/duplicates/slash/type-collision/omit-hide); accelerator parity vs capture-complete empty %o:; catalog tags-list 133; help fixtures; docs-gen + docs-check; just lint; epic-symbols empty.

## Dependencies

- **Blocks:** [bob-cli-106.3](bob-cli-106.3.md) ◐ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-106.5](bob-cli-106.5.md) ◐ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.1/README.md) | [bob-cli-106.1](bob-cli-106.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-106.1][1] | Need the phase scope, design file, notes, and DECISIONS | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.1/README.md

<!-- sase:referenced-by:end -->
