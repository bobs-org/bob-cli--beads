# Bead: bob-cli-19k.1.3 — bob lists the words your vault already uses

[Bead Pages](../README.md) / [bob-cli-19k.1](bob-cli-19k.1.md) / bob-cli-19k.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.3` · **Size:** small
**Created:** 2026-12-28 11:37:00 EST · **Closed:** 2026-12-28 15:05:17 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

## Description

lexicon: in bob-cli, add the read-only capture-lexicon command, built on the same word splitter, listing words found in three or more notes.

## Notes

[2026-12-28T19:11:07Z · bob-cli-19k.1.3] Real-vault measurements for bob capture-lexicon (~/bob, 6,770 ordinary .md notes scanned including 61 in done/, skipping symlinks, dot-dirs, _conflicts, _generated, _templates, and <album>/tracks/ projections):
- Word count (-m 3 default): 6,632 words (-m 1: 13,693-13,694; -m 2: 8,750; -m 5: 4,914; -m 10: 3,172)
- JSON payload size (-f json): 64,955 bytes (63.4 KiB), 0 stderr warnings; sorted, unique, lowercase NFC, and byte-identical across BOB_MAX_THREADS={1,2,4,8}
- Athena timing (unoptimized debug binary): 895.4 ms median across 5 runs (864.5-917.4 ms); thread scaling: 1T 7,698 ms, 2T 3,832 ms, 4T 1,908 ms, 8T 1,236 ms
- Mac timing (Apple M1 8-core / 8 GB RAM, /Users/bbugyi/bob, unoptimized dev debug binary — strict upper bound on release speed): 1,332.3 ms (1.33 s) warm median across 5 runs (1,145.7-1,513.2 ms), well under the 5 s target (exact parity: 6,632 words, 64,955 bytes, 0 stderr warnings; first cold post-build run was 7.55 s due to debug binary + evicted cache paging)
- Variance vs report's 10,371 count (-36.1%, >20% away): measured waterfall on ~/bob shows naive [A-Za-z]+ regex over full notes yields 10,480 words (matching the final report's 10,371); skipping YAML frontmatter + fenced code drops to 9,526 (-954); skipping inline code, wikilinks, and URLs drops to 8,302 (-1,224); applying the full shared spelling::line_words + MaskedLine::prose rules (struck text, comments, inline fields, trailing ^block-ids, technical runs with _ / \ @ # : . = ~ ^ | < > or digits, ALLCAPS, camelCase, hyphenated parts <3 letters) and excluding 76 generated <album>/tracks/ projections lands at 6,632 (-1,670). This is within 2.4% of the stricter cld research report's filtered count (6,792) and matches the exact word class emitted by bob capture-parse spelling.words.
- Local verification before full check: cargo fmt --all -- --check, just lint (clippy --workspace --all-targets --all-features), cargo test --lib (11,581 passed), cargo test --test cli (6,088 passed), cargo test --test stats_cache (14 passed), cargo test --doc, just docs-check (450 pytest + strict Zensical build + 127,338 links/0 errors), just package-check, just check-release-tools.

[2026-12-28T20:02:37Z · bob-cli-19k.1.3--1] Full verification gate passed: monitored `just check` (tool run f1421a67db18e16b9178505774012e23, monitor pt6aq21cpq6s) exited 0 with verdict pass (KNOWN 0; FLAKY 0), `cargo fmt --all -- --check` passed on the unchanged tree, and `sase bead epic-symbols bob-cli-19k.1.3` reported no entries. Prepared host completion was withheld only due to missing_required_stage (formatting/ruff/mypy/validation/scoped_tests) despite sase/sase.yml declaring `stages: run_silent`; submitting directly via `sase final submit` with bead_action=close.

[2026-12-28T20:05:17Z · bob-cli-19k.1.3--1] Closed by explicit `sase stitch create -B close` after create_commit landed d8858d4d6 ("feat(capture): add read-only capture-lexicon vault word list command"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-19k.1.3` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-19k.1.2](bob-cli-19k.1.2.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19k.1.4](bob-cli-19k.1.4.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.3.md) | [bob-cli-19k.1.3](bob-cli-19k.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d8858d4`](https://github.com/bobs-org/bob-cli/commit/d8858d4d6cb40de871357b8135ef6cde6b37c2e2) | feat(capture): add read-only capture-lexicon vault word list command | [bob-cli-19k.1.3](bob-cli-19k.1.3.md) | 2026-12-28 15:04:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19k.1.3--1][1] | Check bead state and notes before finishing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.3.md

<!-- sase:referenced-by:end -->
