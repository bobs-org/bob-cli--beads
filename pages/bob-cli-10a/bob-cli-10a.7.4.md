# Bead: bob-cli-10a.7.4 — Live doctor link audit, audit tests, measured backfill proposal, and docs links

[Bead Pages](../README.md) / [bob-cli-10a.7](bob-cli-10a.7.md) / bob-cli-10a.7.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md) · **Assignee:** `bob-cli-10a.7.4` · **Size:** small
**Created:** 2026-12-17 00:36:40 EST · **Closed:** 2026-12-17 03:48:38 EST
**Plan:** [202612/ref\_pdf\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_links_finish.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-10j][1] | Audit counts, cold and warm timing and proposal for this separate repair |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10j/README.md

<!-- sase:links:end -->

## Description

audit-and-docs: re-classify vault-dependent link classes on every doctor run, add the missing audit fixtures, measure the real library read-only, propose the relink backfill with counts, and link the plugin bob-ref-uri doc.

## Notes

[2026-12-17T08:47:21Z · bob-cli-10a.7.4] PROPOSED FOLLOW-UP: Approval-gated relink backfill for 167 of 704 bob-rendered PDFs (890 dead links: 878 relative · 5 GoToR · 7 unknown scheme) — dry-run by default, coordinated .forMerging writes, one scoped commit (parent R7, decisions:open-pdf-writes-are-coordinated).

[2026-12-17T08:47:23Z · bob-cli-10a.7.4] Measured read-only `bob ref doctor` on the real library with an isolated XDG_CACHE_HOME (debug bob binary, never wrote vault PDFs). Cold 22:08.55, warm 13:44.85. pdf links: warn (167 of 704 PDFs carry 890 links that cannot open (878 relative · 5 GoToR · 7 unknown scheme)); carried files: ok (none recorded). Cache file 2.6 MiB. Top 10: stripe_industry_screen_prep (43), bob_cli_release_train_recovery (22), pypi_release_reliability_design_and_work_split (20), track_card (19), area_project_property_cards (18), hermes_agent_sase_provider (17), commute_audio_from_markdown (15), waiting_on_remote_machine_agents (14), stranger_alumni_referral_outreach (13), blocked_reason_marks (12).

[2026-12-17T08:48:38Z · bob-cli-10a.7.4] Live doctor cache stores PDF facts (URI/action, page, dest_exists) and re-classifies vault-dependent obsidian://open and bob-ref on every run. Tests: cache-hit after deleting a vault target reports missing; goto_missing and ftp unknown_scheme fixtures; row and top-10 warning text. docs/highlights-create.md links reference/plugins/bob-ref-uri.md; docs/ref.md documents live reclassification. Doctor unit tests and just docs-check passed. Measured 167 of 704 PDFs / 890 dead links; backfill proposed as follow-up. No --epic-symbol leftovers.

## Dependencies

- **Depends on:** [bob-cli-10a.7.1](bob-cli-10a.7.1.md) ✓ · ⧖ 2026-12-17
- **Depends on:** [bob-cli-10a.7.2](bob-cli-10a.7.2.md) ✓ · ⧖ 2026-12-17
- **Depends on:** [bob-cli-10a.7.3](bob-cli-10a.7.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.4.md) | [bob-cli-10a.7.4](bob-cli-10a.7.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a680456`](https://github.com/bobs-org/bob-cli/commit/a680456ef8e537064363ea3cf3f278c5950ea008) | fix(highlights-ref): reclassify vault-dependent doctor PDF links live | [bob-cli-10a.7.4](bob-cli-10a.7.4.md) | 2026-12-17 04:20:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.7.4--1][1] | Confirm phase status before host-completion recovery submit | 1 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md

<!-- sase:referenced-by:end -->
