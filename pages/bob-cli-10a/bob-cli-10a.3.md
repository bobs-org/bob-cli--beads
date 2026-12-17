# Bead: bob-cli-10a.3 — Post-render link gate on every bob-rendered PDF

[Bead Pages](../README.md) / [bob-cli-10a](README.md) / bob-cli-10a.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.3` · **Size:** medium
**Created:** 2026-12-16 16:03:06 EST · **Closed:** 2026-12-16 22:06:27 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

## Description

gate: shared lopdf link classifier run on each fresh render before cataloging or filing; strips and warns in production, fails tests, keeps catalog equal to PDF.

## Notes

[2026-12-17T03:06:16Z · bob-cli-10a.3] PROPOSED FOLLOW-UP: just docs-check fails identically on clean HEAD (plugin-apis.md 9942/8000, task-status-cycler.md 6044/6000 budgets + 1 lint error); pre-existing, not from gate docs paragraph — see bob-cli-105.11 docs budget follow-up

[2026-12-17T03:06:27Z · bob-cli-10a.3] Gate wired into render_temp_pdf_from, render_note_pdf/render_profile_pdf, render_meeting_pdf, and web clip routes; strips scheme-less/GoToR/Launch/unknown/missing with warning and catalog filter, fails in tests. Verified: link_gate 4 passed, local_links 14 passed, meetings 47 passed, pdf/code_catalog 8 passed, just fmt+lint clean, epic-symbols empty. Docs-check pre-existing failure recorded as follow-up.

## Dependencies

- **Depends on:** [bob-cli-10a.2](bob-cli-10a.2.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-10a.4](bob-cli-10a.4.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-10a.6](bob-cli-10a.6.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.3/README.md) | [bob-cli-10a.3](bob-cli-10a.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d3c35da`](https://github.com/bobs-org/bob-cli/commit/d3c35da9abf581ba7c4b5d35169686d970446e1e) | feat(highlights): post-render link gate on every bob-rendered PDF | [bob-cli-10a.3](bob-cli-10a.3.md) | 2026-12-16 22:07:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-10a.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md

<!-- sase:referenced-by:end -->
