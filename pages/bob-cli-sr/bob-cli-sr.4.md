# Bead: bob-cli-sr.4 — Bob Mac Capture renders Bob's preview rows and refusals once

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.4` · **Size:** medium
**Created:** 2026-12-01 12:12:52 EST · **Closed:** 2026-12-01 15:39:55 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

mac-preview-rows: in bob-mac-capture, prefer `preview_rows` over stitching, render clip rows tinted at their real indentation, and show a coded Bob refusal once with Copy Diagnostic and no Retry (Retry stays for I/O failures). Gate the work on macOS CI.

## Notes

[2026-12-01T20:39:55Z · bob-cli-sr.4--1] macOS CI green run 46734152626 SHA c1ce320f9f9eedfcf3b41409c8215bfa44c2ce03 (macOS 26 SwiftPM: Lint/Build/Test/Bundle/Verify/Launch/Install all ok). Portable suite 2990 tests 0 failures; docs-check passes (docs/capture-previews.md under 6000-word budget). epic-symbols empty. Linked bob-mac-capture worktree left uncommitted for review.

## Dependencies

- **Blocks:** [bob-cli-sr.13](bob-cli-sr.13.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.3](bob-cli-sr.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.4.md) | [bob-cli-sr.4](bob-cli-sr.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@5315550`](https://github.com/bobs-org/bob-mac-capture/commit/53155504cd0882fe6411fadba06bdc131efb3d52) | feat(mac-capture): render preview rows and coded refusals once | [bob-cli-sr.4](bob-cli-sr.4.md) | 2026-12-01 15:41:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.4--1][1] | Verify phase scope and close after green macOS CI | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.4.md

<!-- sase:referenced-by:end -->
