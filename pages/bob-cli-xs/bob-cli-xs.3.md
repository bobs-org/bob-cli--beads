# Bead: bob-cli-xs.3 — Structural rules on typed writes, and \`bob records reorder\`

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.3` · **Size:** medium
**Created:** 2026-12-13 18:15:10 EST · **Closed:** 2026-12-13 22:57:04 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

prose_rules: refuse typed writes that would strand a fold or break a host, add the `order.move` op and `bob records reorder`, and apply the same rules to capture and `bob records new`.

## Notes

[2026-12-14T03:56:44Z · bob-cli-xs.3] HANDOFF for clients (bob-cli-xs.8 and the beats sheet). Refusal codes: prose_role_required, prose_host_required, prose_host_invalid, prose_host_section, prose_host_on_non_fold, prose_anchor_has_folds. Every refusal has error.field and a ready-to-show error.hint; the batch form and flag form also name error.stem. prose_anchor_has_folds adds error.affected[]: beat rows as on disk now (stem, title, status, role, order, cue, lead, section, host, fingerprint), enough to write the follow-up envelope without another read. Capture returns the same keys flat, beside its string error. A ready prose album returns the fresh plan as top-level prose on every bob records update and reorder, dry run included; a held binding returns none and refuses nothing. order.move works only in an expect_records envelope: {"op":"order.move","stem":S,"before"|"after":STEM} or "first":true / "last":true. It runs after the field ops, so one envelope can re-host and place. The moved record needs a fingerprint; renumbered siblings do not, and they come back in records[] and inverse. A regroup without an order op clears the stale order and reports it in changed[]. Send inverse back untouched: its restore block is what lets the undo of a repair through. Single-form inverse_ops has no such exemption, so card edits that may need undo should use expect_records.

[2026-12-14T03:56:50Z · bob-cli-xs.3] PROPOSED FOLLOW-UP: likely cause of the diagrams swap flake tracked by bob-cli-s6 — highlights_ref::diagrams::tests::swap_native always uses TempDir::new("swap-native"), and that path is keyed only by name and process ID. swap_preserves_identifier_and_drops_source_in_native and swap_replaces_local_svg_image_and_keeps_caption_width both call it, so in one test process they delete and overwrite each other. Seen in one full just check on 2026-12-13: the SVG test read back the other test's fig-flow document. It passed on the next full check and alone on clean 27a9925c; 200 isolated runs on the clean base did not reproduce it. Fix: add a counter to TempDir::new.

[2026-12-14T03:57:04Z · bob-cli-xs.3] Verified. Rules: one function (albums/prose_rules.rs) judges the album before and after a write for records update (flags, envelope, batch), records new, and record capture. order.move, clear-on-regroup, bob records reorder, and the fresh prose plan on every update are in. TESTS: just check green (second run; the first run hit the known bob-cli-s6 diagrams flake, see the follow-up note), just docs-gen and docs-check green. 12 unit tests incl. 3 property tests (also run at 20000 cases) and 13 CLI tests cover each refusal, its hint and affected list, every hinted fix passing, unrelated edits on broken records, anchor plus folds in one envelope and one capture, gap reuse, renumbering, and undo to the original bytes. BUDGETS (64-core athena, load about 25, base 27a9925c vs this change, local-install builds, scratch copy of the live vault): capture keystroke lanes unchanged; randomised A/B of 400 runs gives parse-plain p50 7.62 vs 7.68 ms, p95 9.6 vs 9.7; capture -d p50 11.87 vs 11.86. Beat writes on a 75-record bound copy of sase_blog_zettel, p50/p95 ms over two runs of 60: one update 230-238/259-267 before, 236-242/260-268 after; 9-beat envelope 224-225/242-256 before, 234-235/256-266 after; reorder 241/263-274 (new); refusal 244-248/260-314 (new); one-field beat capture dry run 19/21 before, 21-22/25-26 after. albums sync -d with no bound album: zero changes. Unbound albums: albums list/check/sync -d, records check/show/update/new, envelopes, capture -d and one real write were byte-identical between the two builds. Live vault was only read.

## Dependencies

- **Depends on:** [bob-cli-xs.1](bob-cli-xs.1.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.12](bob-cli-xs.12.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xs.2](bob-cli-xs.2.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.8](bob-cli-xs.8.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md) | [bob-cli-xs.3](bob-cli-xs.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`788b4d6`](https://github.com/bobs-org/bob-cli/commit/788b4d6994c15885d6f0666bb2e6e017ad1dd5c9) | feat(records): keep a prose album's draft whole on typed writes | [bob-cli-xs.3](bob-cli-xs.3.md) | 2026-12-13 23:18:52 EST |
| bob-cli | [`4a2d594`](https://github.com/bobs-org/bob-cli/commit/4a2d59447f982bb3189158cce44f4e572239cc94) | docs(reference): trim the JSON outputs page under its word cap | [bob-cli-xs.3](bob-cli-xs.3.md) | 2026-12-13 23:35:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | Collect measured budgets and follow-ups for the hand-off | 1 |
| read-by | [agent:bob-cli-xs.2][2] | See what the dependent phase needs from this one | 1 |
| read-by | [agent:bob-cli-xs.3][3] | Confirm the close landed | 4 |
| read-by | [agent:bob-cli-xs.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][5] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
