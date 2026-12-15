# Bead: bob-cli-ey.1 — bob-cli % directives, bare-# type menu, %t templates, and @@ cleanup

[Bead Pages](../README.md) / [bob-cli-ey](README.md) / bob-cli-ey.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2x.linker.w0` · **Assignee:** `bob-cli-ey.1` · **Size:** large
**Created:** 2026-10-31 12:52:03 EDT · **Closed:** 2026-10-31 23:25:39 EDT
**Plan:** [202610/capture\_drawers\_and\_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/capture_drawers_and_directives.md)

## Description

cli-directives: add the `%c`/`%c<N>`/`%n`/`%t`/`%l` directive lexer and the `directive` completion context; make a bare edge `#` an incomplete type marker with `initial_selection: none`; split clipboard parsing from reading (`--no-clip`, `clip.status`); frame templates with `%t` and render shelf drafts that way; delete trailing `#`, `%`/`%N`/ `%header`, `URL %`/`URL @`, `@@template:`, `@@@`, and `@@route+id`; add `grammar: 2`; update help, docs, and the Capture and Bulk Capture glossary strands.

## Notes

[2026-11-01T03:26:15Z · bob-cli-ey.1.1.land] Phase cli-directives is complete. Child epic bob-cli-ey.1.1 is closed after its six phases and the land-cleanup tale: dead parse_clip_markers / _with_clip_control plumbing deleted, %l/%c prose sweep finished, %n completion detail aligned with execution. just check and just docs-check pass. grammar: 2 is emitted by capture-parse and capture-complete. sase bead epic-symbols bob-cli-ey.1 listed none.

[2026-11-01T03:26:20Z · bob-cli-ey.1.1.land] mac-directives (bob-cli-ey.3) may now start: bob emits grammar: 2 in capture-parse and capture-complete.

## Dependencies

- **Blocks:** [bob-cli-ey.2](bob-cli-ey.2.md) ✓ · ⧖ 2026-10-31
- **Blocks:** [bob-cli-ey.3](bob-cli-ey.3.md) ✓ · ⧖ 2026-10-31

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ey.7.land--1][1] | Parent closeout recheck per capture_retype_closeout section 5 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ey.7.land.md

<!-- sase:referenced-by:end -->
