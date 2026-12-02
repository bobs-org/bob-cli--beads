# Bead: bob-cli-sr.13 — Bob Mac Capture clip targets, grouped cards, and clip\_changed

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.13

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.13` · **Size:** medium
**Created:** 2026-12-01 12:12:53 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

mac-clip-destinations: in bob-mac-capture, decode `clips[]` and block-row `clip` provenance. Clip card headers name the target, several sites share one grouped card with thumbnails deduped by saved path, and in-place text is not repeated. Submit passes the previewed digest, and `clip_changed` refreshes the preview. Gate the work on macOS CI.

## Dependencies

- **Depends on:** [bob-cli-sr.11](bob-cli-sr.11.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.12](bob-cli-sr.12.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.4](bob-cli-sr.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.13/README.md) | [bob-cli-sr.13](bob-cli-sr.13.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:h7][1] | Check status of in-progress phases for the %c user guide | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.h7/README.md

<!-- sase:referenced-by:end -->
