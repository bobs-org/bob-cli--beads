# Bead: bob-cli-10a.7 — Finish links in bob-rendered PDFs — bob-ref handler contract and link-gate, ladder, carry, and audit fixes

[Bead Pages](../README.md) / [bob-cli-10a](README.md) / bob-cli-10a.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md) · **Assignee:** `bob-cli-10a.7.land`
**Created:** 2026-12-17 00:36:38 EST · **Closed:** 2026-12-17 06:26:54 EST
**Plan:** [202612/ref\_pdf\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_links_finish.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_pdf_links_finish.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_links_finish.md

<!-- sase:links:end -->

## Description

The remaining bob-cli-10a work is done. obsidian://bob-ref links open the right reference PDF on the Mac through a handler that honors its documented contract. The post-render gate stops stripping links that work (the listen Play link, hand-written Obsidian links) and stops touching third-party PDFs, while it covers every bob-rendered route. Carry and the ladder have no panics or silent under-matches. The doctor audit reports live, uncached link health. Every bob-cli-10a phase's planned tests and docs exist.

## Notes

[2026-12-17T09:31:11Z · bob-cli-10a.7.land] LANDING TRIAGE. Reviewed all four phases, eight child notes and four commits including bob-plugins 334b6dde. No NO COMMIT entries. Both proposed follow-ups were accepted. bob-cli-10a.7.1 #1 duplicates bob-cli-cd (the reopened task already tracks bob-emoji). Reproduced four tracked files via bob plugins sync --no-pull --dry-run and recorded +1, now six reports. bob-cli-10a.7.4 #1 with #2 measurements became large feature bob-cli-10j, linked to that audit and the separate glyph backfill bob-cli-hq. The audit found 890 dead links in 167 of 704 PDFs (878 relative, 5 GoToR, 7 unknown scheme). The backfill requires a dry-run preview, Bryan’s approval after review, coordinated .forMerging writes and one scoped commit. No filed PDF or vault plugin changes in this landing. Parent proposals were already triaged in bob-cli-10a note #3.

[2026-12-17T09:37:25Z · bob-cli-10a.7.land] LANDING REVIEW on a680456e and bob-plugins 334b6dde. Read both plans, reviewer choices, all descendants and notes, phase commits and base-branch changes. Rechecked plugin build and 70 URI tests, deployed navigation matches. The one cross-epic overlap since the child started, 81fe1996, restored the dead local_links::dry_run_line removed in 39a923f3. Removed it again, leaving local_links.rs identical to ccb5f6d1. No epic symbols on either plan. Cannot close yet. Real temporary Git vaults with Pandoc and XeLaTeX showed that both create and -k then scan -i put the carried copy and new store in the pre-sync commit. The ingest commit had only PDF, note and parent. A book -f overwrite -d -j with a carried target prepended a files line, breaking JSON, and -M overwrite -d omitted the human summary. A valid notes/release.2.md link without .md was stripped while ../outside/test.md and an escaping directory symlink survived in both PDF and catalog. The web and dossier gate helper bypasses the test failure rule. Remaining regression tests must exercise the actual commit, printed warnings, stored source and catalog, and real carried, reference and wrapped annotations. The intake and gate fixes and last tests require a finishing tale. Follow-up outcomes in note 1.

[2026-12-17T11:26:54Z · bob-cli-10a.7.land] Landing verified on this tree. just check passed (fmt, clippy with rustc_gate+clippy_gate, workspace tests including lib 10324 passed and cli 5198 passed). just docs-check passed; the plugin-apis.md word-budget warning is the pre-existing bob-cli-zb issue. Intake skip-untracked keeps new carried copies and source.md/code.json out of pre-sync; create_ingests_carried_files_and_store_in_the_specific_ingest_commit and intake_only_drains_carried_files_in_the_specific_ingest_commit prove they join the ingest commit that adds the library PDF and note. gate_rendered_pdf now goes through apply_gate; vault classification uses canonical containment and rejects hidden/escaping paths; dotted note names resolve. Hidden-path warnings, real-render persistence, overwrite -d -j JSON (files: stays off stdout), and docs installation-order are in place. cfd8810b already removed the 81fe1996 unused dry_run_line wrapper. epic-symbols bob-cli-10a.7 is clear. Handler left at bob-plugins 334b6dde. Triage from note 1: 10a.7.1 bob-emoji report remains on bob-cli-cd; 10a.7.4 890 dead links in 167 of 704 PDFs remain on bob-cli-10j. No force.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md) | [bob-cli-10a.7](bob-cli-10a.7.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cfd8810`](https://github.com/bobs-org/bob-cli/commit/cfd8810bc51c83b57d05e9c1e6bccf6d81c5e9f2) | refactor(highlights): remove the reintroduced unused link preview wrapper | [bob-cli-10a.7](bob-cli-10a.7.md) | 2026-12-17 04:44:48 EST |
| bob-cli | [`80b66db`](https://github.com/bobs-org/bob-cli/commit/80b66db86477d5be4d04a1269ef76f6054882052) | fix(highlights): keep carried files in the ingest commit | [bob-cli-10a.7](bob-cli-10a.7.md) | 2026-12-17 06:28:34 EST |
| bob-cli--plans | [`bob-cli--plans@e192f01`](https://github.com/bobs-org/bob-cli--plans/commit/e192f0173dc8cccb65ed38333292b9bbd9abc32d) | docs(plans): mark the ref PDF link epics done | [bob-cli-10a.7](bob-cli-10a.7.md) | 2026-12-17 06:29:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.7.2][1] | Need parent epic DECISIONS and phase list for gate-fixes | 1 |
| read-by | [agent:bob-cli-10a.7.land][2] | Confirm the triage entry ordinal before correcting the note count | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md

<!-- sase:referenced-by:end -->
