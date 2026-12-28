# Bead: bob-cli-19k.1.2 — bob lists the words worth checking

[Bead Pages](../README.md) / [bob-cli-19k.1](bob-cli-19k.1.md) / bob-cli-19k.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.2` · **Size:** medium
**Created:** 2026-12-28 11:37:00 EST · **Closed:** 2026-12-28 13:16:40 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

## Description

words: in bob-cli, add the shared word splitter and the always-present spelling.words byte ranges to capture-parse, with the contract, tests, and lane bench.

## Notes

[2026-12-28T18:16:16Z · bob-cli-19k.1.2] Sample drafts where the plan's tables win over the cdx labels (reciept positions, cdx -> now). Alias of a wikilink is read: 'Check reciept [[reciept#reciept|reciept]]' 1000 -> 1001. TODO owner is ordinary text because no span covers it: 'Send reciept to TODO(reciept): reciept' 101 -> 111. Drawer title is read: 'Do reciept / - **reciept** / - reciept' 101 -> 111. A slash skips the run: 'reciept/voucher overdue' 1 -> 0. An unclosed backtick opens no code in MaskedLine: 'Check `reciept' 0 -> 1. A non-Latin letter rules out the word: 'reciept周' 1 -> 0. The other 32 samples match.

[2026-12-28T18:16:23Z · bob-cli-19k.1.2] For the lexicon phase: call spelling::line_words(line, &mut comment, anchored) in src/native/spelling.rs. It applies the mask and the word rules. Frontmatter and fenced code are the caller's to skip. Wikilinks are masked whole there, so aliases count only in capture drafts. Choices the plan left open: inner punctuation it does not list (comma, ellipsis, parentheses, plus) splits a run, and text touching a template placeholder is skipped as part of a word.

[2026-12-28T18:16:29Z · bob-cli-19k.1.2] PROPOSED FOLLOW-UP: make bench_capture usable on the live vault — two 60-run passes over 5 parse lanes with 2 binaries did not finish in 15 minutes, while the same 5 lanes with 3 binaries took about 30 seconds without its Git status check around every command.

[2026-12-28T18:16:40Z · bob-cli-19k.1.2] capture-parse always ends with spelling.words. Verified: sase tool run check passed on the final code; just docs-check passed; the 38 sample drafts, a 512-case property test, templates, bulk drafts, CRLF, emoji, accents, unfinished markers, and record field kinds are covered; no parse lane is more than 6% slower at p95 on athena or the Mac (numbers in docs/develop/capture-performance.md). Six samples differ from the research labels because the plan's tables win; they are named in the notes.

## Dependencies

- **Blocks:** [bob-cli-19k.1.3](bob-cli-19k.1.3.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19k.1.4](bob-cli-19k.1.4.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-19k.1.2/README.md) | [bob-cli-19k.1.2](bob-cli-19k.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b2cb57c`](https://github.com/bobs-org/bob-cli/commit/b2cb57cf74f217ea71aa415d0fffd62f1059b614) | feat(capture): list the words of a draft worth a spelling check | [bob-cli-19k.1.2](bob-cli-19k.1.2.md) | 2026-12-28 13:18:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19k.1.2][1] | Check for changes before closing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-19k.1.2/README.md

<!-- sase:referenced-by:end -->
