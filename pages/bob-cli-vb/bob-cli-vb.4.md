# Bead: bob-cli-vb.4 — Post card, portable mirror, and live verification

[Bead Pages](../README.md) / [bob-cli-vb](README.md) / bob-cli-vb.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kp](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kp.md) · **Assignee:** `bob-cli-vb.4` · **Size:** medium
**Created:** 2026-12-06 17:07:58 EST · **Closed:** 2026-12-06 21:10:57 EST
**Plan:** [202612/sase\_sh\_publish\_runway.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md)

## Description

launch-tools: add a title-card mode to render_social_card used when the note has no image, a portable absolute-URL Markdown variant in dist/, and the blog-verify-live recipe.

## Notes

[2026-12-07T02:10:46Z · bob-cli-vb.4] PROPOSED FOLLOW-UP: Full-check TUI lane fails identically on clean base (stale sase_core_rs wheel missing 61 bindings, no sase-core checkout for diagnostics); unseen task bead may already track it

[2026-12-07T02:10:57Z · bob-cli-vb.4] launch-tools done: title-card mode in render_social_card (1200x630, deterministic) with blog_import fallback (image_alt=title) when note has no image; portable dist/blog/<slug>.portable.md variant (absolute image URLs, details/blockquotes, minimal frontmatter, canonical closing) written by blog-publish; stdlib blog-verify-live checker + Justfile recipe. Verified: just blog-fixture-check exit 0; 71 targeted tests pass (blog_import, social_card, verify_live, urls, deploy_artifact); sase tool run check green on all lint/docs gates — its TUI test lane fails identically on the clean base (stale sase_core_rs wheel, recorded as PROPOSED FOLLOW-UP). No epic-symbol leftovers.

## Dependencies

- **Depends on:** [bob-cli-vb.3](bob-cli-vb.3.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vb.5](bob-cli-vb.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vb.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.4/README.md) | [bob-cli-vb.4](bob-cli-vb.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vb.4][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.4/README.md

<!-- sase:referenced-by:end -->
