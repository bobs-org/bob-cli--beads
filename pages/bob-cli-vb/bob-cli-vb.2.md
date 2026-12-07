# Bead: bob-cli-vb.2 — Blog configuration and frozen-essay guards

[Bead Pages](../README.md) / [bob-cli-vb](README.md) / bob-cli-vb.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kp](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kp.md) · **Assignee:** `bob-cli-vb.2` · **Size:** medium
**Created:** 2026-12-06 17:07:58 EST · **Closed:** 2026-12-06 18:35:06 EST
**Plan:** [202612/sase\_sh\_publish\_runway.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md)

## Description

blog-ready: enable footnotes, required excerpts, and an author byline; emit per-post OG alt text and dimensions; scan blog posts for sase.sh URLs; exempt published posts from current-terminology guards; and document the frozen-essay rule.

## Notes

[2026-12-06T23:34:47Z · bob-cli-vb.2--1] PROPOSED FOLLOW-UP: Refresh or build the SASE core binding extension before running checks in this checkout — sase tool run check failed at test_dev_extension_exposes_every_collected_name because installed sase_core_rs 0.44.2 is missing 61 required bindings; the same failure reproduces on clean HEAD. Related closed task bob-cli-di covers editable installs downgrading local core wheels, but does not track this exact 0.44.2 signature.

[2026-12-06T23:35:06Z · bob-cli-vb.2--1] Verified the strict throwaway fixture renders the byline, footnotes, admonition, details block, image metadata, and excerpt; missing excerpt and broken blog URL fail as required. just docs-check passed (3,299 URLs). sase tool run check had 1,166 passed and one missing-core-binding failure; the same failure reproduced on clean HEAD and is recorded as a proposed follow-up. epic-symbols reported no leftovers.

## Dependencies

- **Depends on:** [bob-cli-vb.1](bob-cli-vb.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vb.3](bob-cli-vb.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vb.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.2.md) | [bob-cli-vb.2](bob-cli-vb.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vb.2--1][1] | Need the phase scope, decisions, notes, and design file before finishing verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.2.md

<!-- sase:referenced-by:end -->
