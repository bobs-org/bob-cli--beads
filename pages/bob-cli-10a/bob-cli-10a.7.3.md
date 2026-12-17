# Bead: bob-cli-10a.7.3 — Ladder and carry correctness and their missing tests

[Bead Pages](../README.md) / [bob-cli-10a.7](bob-cli-10a.7.md) / bob-cli-10a.7.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md) · **Assignee:** `bob-cli-10a.7.3` · **Size:** medium
**Created:** 2026-12-17 00:36:39 EST · **Closed:** 2026-12-17 02:42:20 EST
**Plan:** [202612/ref\_pdf\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_links_finish.md)

## Description

ladder-carry-fixes: fix the carry index panic, reference-style link prescan, silent collect failure, dot-path disagreements, non-ASCII check-ignore, honest unlink reasons, and dry-run behavior. Retire dead-code allowances and add the ladder, carry, and reference tests the parent plan required.

## Notes

[2026-12-17T07:42:20Z · bob-cli-10a.7.3] Ladder/carry fixes complete. Verified: cargo test --lib 10314 passed; cargo test --test cli docs_reference passed; cargo clippy gate passed; just docs-check passed; local_links 43 tests passed including new panic/prescan/dot/non-ASCII/honest-reason/dry-run/oversize/origin/repo/stem-H1/rename-no-digest/ladder-outcome/collect-failure/dotdir/dryrun tests. Correctness: carry panic fixed (all refused map to Err, plan-index only), reference-style prescan (][ and ]:), collect failure warns + files absent, dotfiles agree with gate (Missing), non-ASCII via core.quotePath=false, honest reasons (CarryUnavailable new, malformed->Missing, opt-out reason Some, dead_code allowances retired), dry-run never copies (carry dry_run flag, overwrite -d files line, -M help corrected to pandoc-may-run), docs sentence after-PDF fixed. Intake already commits carried paths via carried_paths_for_pdf in path_set; hostile [wrap] covers wrapped link.

## Dependencies

- **Depends on:** [bob-cli-10a.7.2](bob-cli-10a.7.2.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-10a.7.4](bob-cli-10a.7.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.3/README.md) | [bob-cli-10a.7.3](bob-cli-10a.7.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ccb5f6d`](https://github.com/bobs-org/bob-cli/commit/ccb5f6d1d24727decf97b06f2cf3f06fb69b33ec) | fix(highlights-ref): close ladder and carry correctness gaps | [bob-cli-10a.7.3](bob-cli-10a.7.3.md) | 2026-12-17 02:43:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.7.3][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md

<!-- sase:referenced-by:end -->
