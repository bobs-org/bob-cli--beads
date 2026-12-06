# Bead: bob-cli-ur.1 — bob-cli: field.add carries a description, legacy gaps warn, menus and records show say it

[Bead Pages](../README.md) / [bob-cli-ur](README.md) / bob-cli-ur.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ht](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ht.md) · **Assignee:** `bob-cli-ur.1` · **Size:** medium
**Created:** 2026-12-06 03:36:48 EST · **Closed:** 2026-12-06 06:20:27 EST
**Plan:** [202612/described\_album\_fields.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md)

## Description

contract: let field.add carry a field description and emit it from field.remove inverses, warn album_field_description_missing, advertise album_field_descriptions_v1, add the description to capture's field-key menu, zsh, bob records show, and the create teaching example, and post the coordination notes on bob-cli-uk.

## Notes

[2026-12-06T10:03:23Z · bob-cli-ur.1--2] Benchmark and vault evidence (2026-12-06): historical complete-field-key baseline was p50 14.207 ms / p95 20.914 ms. Same-host A/B on apollo found parent p50 42.976 / p95 56.748 ms and this change p50 40.867 / p95 48.055 ms (current vs parent: p50 -4.9%, p95 -15.3%). After the host load fell to 2.49/3.73/5.23 on 16 CPUs, current rerun was p50 43.988 / p95 46.075 ms; compared with parent p50 it is +2.4% (within the 20% regression limit), and p95 is below the 50 ms ceiling. Both binaries were far slower than the historical baseline, indicating shared host-load variance rather than a change-specific slowdown. Vault read-only checks: albums sync dry-run ok=true, changed=0; albums check ok=true, 8 albums, 303 records, 0 errors, 25 warnings including 8 album_field_description_missing; no vault backfill or track changes. epic-symbols reports no leftovers. Final just check verification remains pending.

[2026-12-06T10:27:51Z · bob-cli-ur.1--2] Full just check on the current tree exited 101. Clippy completed with warnings only; Cargo reported both the lib and cli test targets failed. The CLI suite had 4,666 passed and 10 failed: albums::albums_human_list_groups_by_root_and_shows_freshness; albums::albums_list_and_check_json_shape; albums::albums_root_filter_accepts_md_suffix; albums::albums_schema_suggestion_and_healthy_neighbour_are_isolated; highlights::album_create::album_real_create_installs_pdf_with_shown_line; highlights::album_create::record_real_create_installs_pdf_with_own_destination; highlights::create::highlights_create_renders_vault_note_snapshot_when_available; highlights::store_gaps::store_snapshot_create_records_note_snapshot_route; records::update_envelope_capability_in_album_reports; ref_library::recatalog::recatalog_uses_snapshot_reader_for_snapshot_sources. Clean-parent comparison is queued before classifying these as follow-ups or change-caused failures.

[2026-12-06T10:58:49Z · bob-cli-ur.1--3] PROPOSED FOLLOW-UP: clean-parent just check baseline failures — The clean parent at 11b31ee1c815187837e9ddca7220998a9e9e699c failed `just check` (ToolRun 50da29caf094bb18b8e5a479d7a3fc98, clean-parent monitor 5nd4h4j2f9mx, exit 101). Its `bob-obsidian --lib` failures were: native::highlights_ref::callouts::tests::filter_snapshot_and_native_alert_divs; native::highlights_ref::diagrams::tests::collect_finds_attribute_and_nested_fences_on_both_readers; native::highlights_ref::note_snapshot::profile::tests::album_contract_tex_uses_album_profile; native::highlights_ref::note_snapshot::profile::tests::album_record_renders_without_contents; native::highlights_ref::note_snapshot::profile::tests::album_synthetic_renders_with_every_record_destination; native::highlights_ref::note_snapshot::profile::tests::clipped_page_refuses_snapshot_with_plain_markdown_hint; native::highlights_ref::note_snapshot::profile::tests::pandoc_keeps_struck_code_and_fallback_glyphs_renderable; native::highlights_ref::note_snapshot::profile::tests::pandoc_maps_every_contract_construct_to_tex; native::highlights_ref::note_snapshot::profile::tests::renders_contract_with_clean_text_layer_and_metadata; native::highlights_ref::note_snapshot::profile::tests::table_layout_records_prose_tables_on_snapshot_route; native::highlights_ref::note_snapshot::profile::tests::tall_callouts_and_embeds_break_across_pages_with_all_text_present; native::highlights_ref::note_snapshot::profile::tests::tall_photo_is_capped_before_the_page_clip_tripwire; native::highlights_ref::note_snapshot::tests::pandoc_parses_the_complete_contract_as_markdown_ast_when_available; native::meetings::profile::tests::transcript_appendix_starts_on_its_own_page; native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words; native::ref_library::attach::tests::callout_headings_do_not_open_catalog_sections; native::ref_library::attach::tests::source_record_pass_preserves_route_section_numbering. The parent `bob-obsidian --test cli` failures were: highlights::album_create::album_real_create_installs_pdf_with_shown_line; highlights::album_create::record_real_create_installs_pdf_with_own_destination; highlights::create::highlights_create_renders_vault_note_snapshot_when_available; highlights::store_gaps::store_snapshot_create_records_note_snapshot_route; ref_library::recatalog::recatalog_uses_snapshot_reader_for_snapshot_sources. Recompare against the post-fix current-tree check before treating any as outstanding; these are clean-parent follow-up candidates, not findings attributed to this phase.

[2026-12-06T11:20:27Z · bob-cli-ur.1--4] Verification: current just check (ToolRun 4c72137db5af19d9f7e3c87ccc85eadd; monitor tfpyt0bx42g8) exited 101 with 17 bob-obsidian lib tests and 5 CLI tests failed. Compared all test FAILED names against clean-parent just check (ToolRun 50da29caf094bb18b8e5a479d7a3fc98; monitor 5nd4h4j2f9mx): 22 failures each, zero set differences. The exact baseline failures are enumerated in the preceding PROPOSED FOLLOW-UP note. sase bead epic-symbols bob-cli-ur.1 reports no entries. No album field change-specific failure remains.

## Dependencies

- **Blocks:** [bob-cli-ur.3](bob-cli-ur.3.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ur.4](bob-cli-ur.4.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ur.5](bob-cli-ur.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ur.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ur.1.md) | [bob-cli-ur.1](bob-cli-ur.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4a9bdfd`](https://github.com/bobs-org/bob-cli/commit/4a9bdfd948303efea8f3da85f0fbda0220ed4ffd) | feat(albums): add described field metadata | [bob-cli-ur.1](bob-cli-ur.1.md) | 2026-12-06 04:37:47 EST |
| bob-cli | [`4734540`](https://github.com/bobs-org/bob-cli/commit/4734540a82a0763607a72918a12fe6f6359b0004) | test(albums): update field description expectations | [bob-cli-ur.1](bob-cli-ur.1.md) | 2026-12-06 06:01:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.1--3][1] | Review assigned album field bead before recording clean-parent comparison | 1 |
| read-by | [agent:bob-cli-ur.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ur.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
