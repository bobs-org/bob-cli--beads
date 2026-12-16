# Bead: bob-cli-yz.3 — capture.tags configures the tag catalog

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.3` · **Size:** medium
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 18:03:31 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-catalog-config: feat(capture). A lenient per-entry capture.tags loader that drives menu membership, order, descriptions, and accelerators; the built-ins always parse; Bob-written and type-colliding names are refused; edge #<configured-tag> type refusals teach %o:<tag>; docs/configuration.md.

## Notes

[2026-12-15T20:31:23Z · bob-cli-yz.2.1.land] DISCOVERED ISSUE (guidance, from bob-cli-yz.2.1.1 PROPOSED FOLLOW-UP note #1, triaged by the bob-cli-yz.2.1 land agent): the capture.tags loader must replace TaskTagCatalog::builtin() at six production construction lines on master c58ec2e33, not the four the grammar-50 plan named: src/native/capture_parse.rs:147, src/native/capture/plan.rs:303 (strict + dry run), src/native/capture_complete/engine.rs:369, src/native/capture_complete/directives.rs:50 (directive request) AND :126 (snooze_refusal), and src/native/capture_rewrite.rs:547. src/native/capture_related/draft.rs:58 passes task_tags: None (built-in) — decide whether capture-related should read the loaded catalog too; no effect today because task-tag spans do not feed related matching.

[2026-12-15T23:02:39Z · bob-cli-yz.3] Landed for later phases: config::load_task_tags_config(path) -> TaskTagsConfig {catalog, warnings} and config::load_route_scopes_and_task_tags(path) (one read + one YAML parse; used by capture-parse, capture plan/dry-run, capture-complete engine, and both directives.rs sites). TaskTagCatalog::configured(Vec<ConfiguredTaskTag>) builds a present-key catalog: listed entries in config order with only their configured accelerator; seeded names (reserved five + hide) keep Bob spelling/group/hue/description (origin builtin); personal tags are origin config with no group/hue and an empty description unless configured; omitted reserved built-ins are appended listed:false with no accelerator. capture-rewrite loads the catalog only when the draft has a %. capture.tags warnings: stderr on capture-parse, dry-run/commit warnings, and capture-complete warnings on the directive context when the query is empty or starts with o — yz.4 should attach task_tags.warnings to its new task_tag context too. Edge teaching: capture_language::edge_tag_teaching(authored, name, catalog); strict new-task type_not_configured message teaches %o:<tag> (existing-task refusals do not); capture-parse adds an error type_not_configured diagnostic with a DiagnosticRewrite to %o:<tag> on new-task items only (ThemeLookup::accepts_type_name mirrors resolve_accepted_type_name); task_type completion rows gain an optional rewrite {replacement, cursor_after, label, message}. capture_related/draft.rs stays task_tags: None (decided: related matching reads only mode/body, task-tag spans never feed it, so a config read per keystroke would buy nothing).

[2026-12-15T23:02:45Z · bob-cli-yz.3] Bench (debug A/B, master vs this change, both built from the same cargo state, real ~/bob vault, config = live config plus the six-tag capture.tags block). bench_capture -r 11: parse-plain p50 28.6->35.2 ms, parse-typed 41.3->44.8, complete-hash 63.9->70.5, rewrite-alias 16.2->20.2, dry-run-plain 58.8->62.9, dry-run-typed 103.0->110.9 — but athena was loaded by concurrent agents (rewrite-alias moved 4 ms on a path this change does not touch for that draft). An interleaved 30-run A/B (alternating binaries) shows parity: capture-parse "Buy milk" 29.5 vs 29.0 ms p50, "#fix Buy milk" 41.4 vs 41.1, no tags key 29.3 vs 29.0, capture-complete "#" 66.4 vs 67.2; peak RSS within 1 MiB. A first run showed +20 MiB RSS; that was a stale baseline binary, not this change.

[2026-12-15T23:02:57Z · bob-cli-yz.3] PROPOSED FOLLOW-UP: flaky native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — failed once in just check with name_busy ("another print of post_261213 is still running on this host"), then passed 3/3 alone on the unchanged tree; same flake already proposed by bob-cli-z1.1 and bob-cli-z0.6 notes (host-wide print lock contention under concurrent agents).

[2026-12-15T23:03:02Z · bob-cli-yz.3] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md is at 5999/6000 words (reference/ cap), so the new task_type completion row rewrite field and the edge #<tag> type_not_configured parse diagnostic are documented only in docs/capture.md, docs/completion.md, and the capture-complete help — trim json-outputs.md to make room and add them there.

[2026-12-15T23:03:12Z · bob-cli-yz.3] PROPOSED FOLLOW-UP: several internal editor parses still pass task_tags: None (built-in catalog): capture_block_ids.rs (~L190), capture_complete/records.rs (~L132), capture_complete/task_types.rs lead probe (~L426), capture_record.rs, capture_related/draft.rs. A personal %o:<tag> there reads as tag_not_configured inside those parses; harmless today (lead probe diffs diagnostics, the rest read structure only), but threading the loaded catalog would keep every surface on one vocabulary.

[2026-12-15T23:03:19Z · bob-cli-yz.3] PROPOSED FOLLOW-UP: Bob Mac Capture (yz.7 or later) could render the new optional task_type row rewrite (%o:<tag>) in the # menu; the capture-parse type_not_configured diagnostic already carries a DiagnosticRewrite, so existing rewrite chips cover the editor today.

[2026-12-15T23:03:31Z · bob-cli-yz.3] capture.tags loader (config/capture.rs) drives the %o:<tag> catalog: ordered list of names or {tag, description, accelerator}; per-entry warn-and-skip for bad names, Bob-owned tags, case-insensitive repeats, and configured-type collisions (naming both); bad description/accelerator and duplicate accelerators dropped while the tag stays; absent/null key = built-in six; reserved five always parse (unlisted when omitted). Wired into all six production construction sites (capture-parse, capture plan strict+dry-run, capture-complete engine, directives.rs request + snooze_refusal, capture-rewrite) with one shared read for route scopes + tags. Edge #<configured-tag> type refusals teach %o:<tag> on strict capture, capture-parse (DiagnosticRewrite), and task_type completion rows (rewrite), new-task items only. Docs: capture.md Tags section (configuring, warnings, edge teaching, gtd/pre/post caveat), reference/configuration.md capture.tags row + example, completion.md, regenerated capture-complete CLI page; just docs-check passes. Verified: 21 new loader unit tests, 7 new CLI tests (tests/cli/capture/task_tag_config.rs), just check green on first run; second run had 16054 passed / 1 unrelated flake (highlights_ref queued_names, passes 3/3 alone, already noted by z1.1/z0.6). Bench: interleaved A/B shows parity on parse and completion lanes.

## Dependencies

- **Depends on:** [bob-cli-yz.2](bob-cli-yz.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.5](bob-cli-yz.5.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.6](bob-cli-yz.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.3/README.md) | [bob-cli-yz.3](bob-cli-yz.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4361614`](https://github.com/bobs-org/bob-cli/commit/4361614135cdf5c5f0c815c3db330c969e20ae65) | feat(capture): load the %o:\<tag\> catalog from capture.tags | [bob-cli-yz.3](bob-cli-yz.3.md) | 2026-12-15 18:33:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.land][1] | Check yz.3 state to route catalog-loader construction-line guidance | 2 |
| read-by | [agent:bob-cli-yz.3][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.3/README.md

<!-- sase:referenced-by:end -->
