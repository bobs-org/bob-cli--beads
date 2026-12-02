# Bead: bob-cli-sr.5.1.4 — Finish existing notebook and fan-out paths and per-site output

[Bead Pages](../README.md) / [bob-cli-sr.5.1](bob-cli-sr.5.1.md) / bob-cli-sr.5.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) · **Assignee:** `bob-cli-sr.5.1.4` · **Size:** medium
**Created:** 2026-12-01 14:36:27 EST · **Closed:** 2026-12-01 20:32:12 EST
**Plan:** [202612/capture\_clip\_grammar\_41.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md)

## Description

clip-context-adapters: adapt every currently accepted notebook, sub-note, clipboard-note, list, fan-out, and merge-in path to the shared site machinery. Add clips output and parse-span anchors from one model, retaining the legacy clip output. Keep public grammar-40 ownership and refusals until the cutover phase.

## Notes

[2026-12-02T01:32:07Z · bob-cli-sr.5.1.4] PROPOSED FOLLOW-UP: just all still fails on clean-base pomodoro_name_not_configured isolation — same 10 lib tests (capture_pomodoro_name + assembly named-pomodoro) and 2 CLI tests (plan_budget::capture_stale_strict_key_allows_session_starts, task_toggle::capture_task_toggle_batch_uses_staged_snapshots_and_rolls_back) as bob-cli-sr.5.1.3 note #2 / bob-cli-su; reproduced identically on c02481d9

[2026-12-02T01:32:12Z · bob-cli-sr.5.1.4] Notebook, sub-note, list, fan-out, merge-in, and clipboard-note writers now go through plan_clip_sites/assemble_child_rows/clip_site_outputs. Additive clips[] is {site, anchor, target, clip} in draft order; capture-parse clip spans carry the same parent-site anchor under grammar 40. One site keeps legacy clip byte-identical; many sites concatenate lines, first-wins attachment paths, shared snippet/history only, empty entries, mixed modes fall back to lines. Public grammar 40 still folds child %c onto the parent. Verified: just lint, just docs-check, cargo test --lib clip (186), tests::clip_sites (28 including list/clipboard-note/notebook/sub-note/fan-out/merge-in), CLI notebook_notes (27) and clip_notes (9). No leftover --epic-symbol entries. just all fmt+lint pass; its 10 lib + 2 CLI pomodoro_name_not_configured failures reproduce on clean base c02481d9 (follow-up).

## Dependencies

- **Depends on:** [bob-cli-sr.5.1.3](bob-cli-sr.5.1.3.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.5.1.5](bob-cli-sr.5.1.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.5.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.4/README.md) | [bob-cli-sr.5.1.4](bob-cli-sr.5.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`716b617`](https://github.com/bobs-org/bob-cli/commit/716b617a8894c2324ebb0c3b3f112b61858cc727) | feat(capture): adapt remaining clip writers to shared site machinery | [bob-cli-sr.5.1.4](bob-cli-sr.5.1.4.md) | 2026-12-01 20:33:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.5.1.3][1] | Check whether sibling phase is already being worked and its notes | 1 |
| read-by | [agent:bob-cli-sr.5.1.4][2] | Need the phase scope and design file | 7 |
| read-by | [agent:bob-cli-sr.5.1.5][3] | Check recorded clean-base failure note for citation | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.5/README.md

<!-- sase:referenced-by:end -->
