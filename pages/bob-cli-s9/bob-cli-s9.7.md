# Bead: bob-cli-s9.7 — One task index per command and aligned task-index exclusions

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.7` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 12:48:12 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

dedupe-tasks: make plan evaluate its NEXT and PENDING lanes against one shared RichTaskIndex, remove the duplicate scan in projects list, and make the Tasks index path walk honor the shared always-excluded note directories.

## Notes

[2026-11-30T17:48:12Z · bob-cli-s9.7] dedupe-tasks done and verified. (1) plan count_lanes now evaluates NEXT+PADDING lanes against one shared RichTaskIndex (new RichTaskIndex::query_descriptions; query_matching_descriptions reuses it). strace before/after on a fixture vault: lane walk pair appears twice in base, once in new; per-md opens 3->2 with identical lane counts (remaining pass is another plan stage, out of scope). bench_scans A/B on ~/bob, both orders, warm cache, 5 runs: plan median ~2.65s base -> ~1.3s new (~2.1x), projects list ~365ms -> ~290ms (~1.25x), walks unchanged (~4.4s, untouched as expected). (2) projects list single walk: new scan_projects_and_typed_notes reads each md once (project report + typed notes + contents); removed scan_projects/scan_directory/scan_markdown_file; run_list drops its re-read loop. strace: typed notes 3 opens -> 1, plain notes 2 -> 1; output byte-identical via projects CLI tests (34 passed). walk_typed_notes kept for note_ready. (3) Tasks index collect_markdown_paths now honors is_always_excluded_note_directory_name (keeps dot-dir skip; covers _conflicts/_generated/_templates). Consumer check: plan lanes unchanged on fixtures (all plan/freshness/ready/projects CLI suites green, byte-identical); stats has its own already-excluding walk; walks/reconcile do not use the Tasks index; bob query filterless/dashboard surfaces lose _generated/_templates rows by design. Bryan's vault census: _generated has 0 #task lines (1041 files of quoted tag pages), _templates has 3 #task lines (already lane-excluded at query level). docs/dataview.md now states the Tasks index scope. CONTRACT JUDGMENT: recommend marking the stitch commit with ! (filterless bob query --tasks JSON paths/counts change for vaults with tasks under excluded dirs; plugins consume that surface) - no version/CHANGELOG edits made. Tests: full cargo test --workspace green (lib 8414 + 42 binaries incl. cli 4376, 0 failures); tasks_parity goldens updated to the new scope (34->32, 14->13 READY, 9/7->7/6 filterless, renamed goldens); new index test asserts excluded dirs stay out. Pre-existing, left open: just lint fails on clean base too (clippy::collapsible_if in src/native/env.rs:496, local-clippy skew; recorded below). Gated tasks_real_vault_parity not run (needs env + real vault run; inferred safe: ground truth already excludes _templates, _generated has no #task lines). PROPOSED FOLLOW-UP: fix pre-existing just-lint collapsible_if failure in src/native/env.rs:496 so the gate goes green.

## Dependencies

- **Depends on:** [bob-cli-s9.1](bob-cli-s9.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.9](bob-cli-s9.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.7/README.md) | [bob-cli-s9.7](bob-cli-s9.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f8781f6`](https://github.com/bobs-org/bob-cli/commit/f8781f64fe45ef9b973d1fa1a5e5f3add88fab06) | perf!: dedupe vault scans for plan lanes and projects list | [bob-cli-s9.7](bob-cli-s9.7.md) | 2026-11-30 12:49:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.7][1] | Need the phase scope and design file | 2 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][3] | Follow-up risk review: check worker notes for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
