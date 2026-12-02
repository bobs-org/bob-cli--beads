# Bead: bob-cli-sr.5.1.3 — Place clip sites in task and ordinary note blocks

[Bead Pages](../README.md) / [bob-cli-sr.5.1](bob-cli-sr.5.1.md) / bob-cli-sr.5.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) · **Assignee:** `bob-cli-sr.5.1.3` · **Size:** medium
**Created:** 2026-12-01 14:36:27 EST · **Closed:** 2026-12-01 19:00:30 EST
**Plan:** [202612/capture\_clip\_grammar\_41.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md)

## Description

clip-block-assembly: make the task and ordinary-note planners consume effective clip sites and splice them after their anchor subtrees or in slots. Preserve requirement canonicalization, drawer identity, preview roles, and imported-data escaping. Grammar 40 still supplies only its existing effective parent site.

## Notes

[2026-12-02T00:00:05Z · bob-cli-sr.5.1.3] PROPOSED FOLLOW-UP: line-owned parse still refuses a clip-only drawer header — `Plan trip\n- **Future Work** %c` (and `- #future-work %c`) with no nested notes hits empty_bold_container_error / empty_drawer_bullet in capture_language/drawer_bullet.rs finish_execution_drawer_bullets (and the editor-parse twin), although the outer plan says a drawer holding only a clip is not empty. The planner already places it (tests/clip_sites.rs drawer_sites_become_drawer_entries uses a structured item). The cutover (bob-cli-sr.5.1.5) must accept a clip-bearing header in line-owned mode while the grammar-40 adapter keeps today's refusal, or grammar 40 would write an empty drawer.

[2026-12-02T00:00:12Z · bob-cli-sr.5.1.3] PROPOSED FOLLOW-UP: clean-base test failures unrelated to clip placement — on base cb610dd7 (and CI run 46759442794) tests/cli capture::plan_budget::capture_stale_strict_key_allows_session_starts and capture::task_toggle::capture_task_toggle_batch_uses_staged_snapshots_and_rolls_back fail with pomodoro_name_not_configured after e812f1b1 closed Pomodoro-name minting to configured types; locally 10 lib tests (capture_pomodoro_name::tests::{names_a_placeholder_with_a_plus…, names_a_crlf_note…, recovers_a_shifted_line…, dry_run_returns_the_plan…, names_a_placeholder_on_an_lf_note…} and capture::tests::assembly::{named_pomodoro_link_creates_in_empty_and_crlf_sections, named_pomodoro_link_creates_placeholder_on_no_open_match, named_pomodoro_creation_ignores_cancelled_nested_and_fenced_entries, completed_multiword_reuse_keeps_spelling, exact_name_literal_creates_exact_spelling}) also fail identically on the clean base because they read the developer's real ~/.config/bob/config.yml types (test isolation leak). CI also shows highlights_ref::create::meet_route::tests failures. No existing bead tracks these.

[2026-12-02T00:00:18Z · bob-cli-sr.5.1.3] PROPOSED FOLLOW-UP: `--clip` on a multi-note `@route+id` item reports the `%c` multi-note copy instead of the `--clip` copy — plan.rs injects request.forced_clip into parsed.clip before refuse_multi_note_markers runs, so its `--clip` branch is unreachable (pre-existing; now refused before clipboard I/O).

[2026-12-02T00:00:30Z · bob-cli-sr.5.1.3] Task and ordinary-note planners now consume effective clip sites (new capture/clip_sites.rs). effective_clip_sites yields the parent site, then child sites in draft order, and `--clip` injects only when no line has a site. ClipSnapshot sizes its single history read across all sites. plan_clip_sites gives the parent site its old indent and ParentLine bytes; child sites and slots render at their own depth with ClipRowStyle::NewAnchor, which escapes a leading checkbox while defuse_drawer_header still applies. assemble_child_rows puts each site after its anchor subtree and each slot in place; a missing anchor is an invariant io error. Same-line existing requirements, merged duplicate drawer headers (carrier slot), and requirement canonicalization use the same rows. preview_rows roles now match by ancestor path, so equal text keeps its role. Multi-note refuses any site before clipboard I/O; notebook child sites hit an invariant error until 5.1.4; refusal planners check has_clip_site. Verified: 18 new structured-plan tests in capture/tests/clip_sites.rs pass. Public grammar-40 bytes are unchanged: the full cli suite has 4499 passing; its only 2 failures, plus 10 lib failures, reproduce identically on clean base cb610dd7 (pomodoro_name_not_configured, recorded as a follow-up). cargo fmt --check and just lint pass. No epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-sr.5.1.2](bob-cli-sr.5.1.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.5.1.4](bob-cli-sr.5.1.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.5.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.3/README.md) | [bob-cli-sr.5.1.3](bob-cli-sr.5.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c02481d`](https://github.com/bobs-org/bob-cli/commit/c02481d9f4101fed1881e294bf1870f578ff940e) | feat(capture): place line-owned clip sites in task and note blocks | [bob-cli-sr.5.1.3](bob-cli-sr.5.1.3.md) | 2026-12-01 19:01:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.5.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-sr.5.1.4][2] | Need previous phase close note and remaining work | 2 |
| read-by | [agent:bob-cli-sr.5.1.5][3] | Check recorded line-owned follow-up for overlap | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.5/README.md

<!-- sase:referenced-by:end -->
