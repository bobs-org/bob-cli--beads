# Bead: bob-cli-sr.10 — Clips in record notes

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.10` · **Size:** medium
**Created:** 2026-12-01 12:12:53 EST · **Closed:** 2026-12-02 03:44:31 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-records: `%c` on record create and update parent lines files into `## Notes`, on note bullets nests or slots, and on bold sections lands under `## <Section>`; `field::` values stay opaque. Clipboard checkbox lines follow the record_checkbox decision, and `--clip` is admitted the same way.

## Notes

[2026-12-02T08:44:11Z · bob-cli-sr.10] PROPOSED FOLLOW-UP: Refresh docs/reference/glossary.md from current generated inputs — just docs-check still reports stale generated drift on this clean-base phase checkout; bob-cli-sa.5 recorded a prior regeneration, and this phase did not modify glossary inputs.

[2026-12-02T08:44:31Z · bob-cli-sr.10] Implemented record-note %c placement across create/update parent lines, note and nested bullets, slots, and bold sections; kept field values opaque and checkbox rows escaped. Verified capture-parse anchors and record % menu; all 61 capture::record CLI tests pass. Epic symbols are clear. just docs-check remains blocked by pre-existing generated docs/reference/glossary.md drift, recorded as a proposed follow-up.

## Dependencies

- **Blocks:** [bob-cli-sr.12](bob-cli-sr.12.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.5](bob-cli-sr.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.10/README.md) | [bob-cli-sr.10](bob-cli-sr.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8bfc5d2`](https://github.com/bobs-org/bob-cli/commit/8bfc5d2106fdc3e0df6fe6ab00c3af39b526b83a) | feat(capture): support clips in record notes | [bob-cli-sr.10](bob-cli-sr.10.md) | 2026-12-02 03:46:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.10][1] | Need the phase scope, prior notes, and design file before continuing assigned work | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.10/README.md

<!-- sase:referenced-by:end -->
