# Bead: bob-cli-10a.7.2 — Link gate keeps working links and covers every bob-rendered route

[Bead Pages](../README.md) / [bob-cli-10a.7](bob-cli-10a.7.md) / bob-cli-10a.7.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md) · **Assignee:** `bob-cli-10a.7.2` · **Size:** medium
**Created:** 2026-12-17 00:36:39 EST · **Closed:** 2026-12-17 01:36:30 EST
**Plan:** [202612/ref\_pdf\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_links_finish.md)

## Description

gate-fixes: expect the listen Play link, skip direct third-party PDFs, resolve hand-written obsidian://open links the way Obsidian does, URI-tolerant catalog filtering, gate web collections and ingest captures, turn the gate on in render tests, and prove that stamping keeps link annotations.

## Notes

[2026-12-17T06:36:02Z · bob-cli-10a.7.2] Audiobook and podcast dossiers are bob-rendered via render_dossier; gated on create, overwrite, and ingest, and persist/stage catalogs filter stripped links.

[2026-12-17T06:36:30Z · bob-cli-10a.7.2] Verified: listen Play URI is an expected gate path; third-party kind=pdf captures stay byte-exact; handwritten obsidian://open resolves like Obsidian (path +/- .md, unique basename, in-vault symlink, other vault=ok_uri); catalog filter uses pdf_links::same_uri; collections, ingest, audiobook, and podcast dossier renders are gated and catalogs drop stripped links; render_temp_pdf/render_note_pdf/render_meeting_pdf tests pass a vault so findings fail; stamp_and_install keeps obsidian://open and obsidian://bob-ref. just check passed; just docs-check passed; epic-symbols empty.

## Dependencies

- **Blocks:** [bob-cli-10a.7.3](bob-cli-10a.7.3.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-10a.7.4](bob-cli-10a.7.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.7.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.2/README.md) | [bob-cli-10a.7.2](bob-cli-10a.7.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d470fed`](https://github.com/bobs-org/bob-cli/commit/d470fed8dd3bee2b05ea7a10c618e49a7fc13c4c) | fix(highlights): keep working PDF links and gate every bob-rendered route | [bob-cli-10a.7.2](bob-cli-10a.7.2.md) | 2026-12-17 01:38:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.7.2][1] | Need the phase scope, design file, notes, and DECISIONS | 3 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md

<!-- sase:referenced-by:end -->
