# Bead: bob-cli-sz.1 — bob-cli: Go To on \`\\\` and \`\\\\\`, item-start \`/\` types \`#\`

[Bead Pages](../README.md) / [bob-cli-sz](README.md) / bob-cli-sz.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.h2` · **Assignee:** `bob-cli-sz.1` · **Size:** medium
**Created:** 2026-12-02 07:34:11 EST · **Closed:** 2026-12-02 14:08:56 EST
**Plan:** [202612/backslash\_goto\_slash\_item\_start.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_goto_slash_item_start.md)

## Description

bob_grammar: move the Go To claims, picker descriptor, and grammar revision to `\`/`\\`; move the item-start `#` alias and tip to `/`; update help, docs, tests, and the three glossary strands.

## Notes

[2026-12-02T13:20:04Z · bob-cli-sz.1] PROPOSED FOLLOW-UP: Restore repo-wide rustfmt cleanliness in unchanged tests/cli/capture/complete_task_types.rs; `just fmt` reports formatting diffs at its lines 178 and 194 from the clean base.

[2026-12-02T19:08:56Z · ha.w0--code] Verified at bob-cli d6bbf9bd. `just docs-check` passes: `#double-slash-picker` now starts with `note_goto` picker, and search_smoke.yml has literal `\<query>` / `\\<query>` queries plus the `task_goto` / `note_goto` cases. `just fmt` is clean. Live bob: `capture-complete -c 1 -- '\'` is `task_goto` scope `\` continuation `['\\']`; `-c 2 -- '\\'` is `note_goto` scope `\\` removal `1..2`; `capture --dry-run -- '\fix'` exits 2 (T3); `'/fix'` captures `#task /fix`; rewrite `'/'` is `#` alias `hash_item_start` key `/`; bare `'\'` is unchanged; `Buy milk \` at cursor 10 is `%` alias `directive_menu`. `cargo test --lib native::capture_language` 1004 passed; `cargo test --test cli capture::` 2351 passed. `just lint` is still the five t1 clippy errors (collapsible_if at capture_drawers.rs:491,648 and relation_labels/scan.rs, items_after_test_module at capture_complete/cli.rs:584); recorded on bob-cli-t1 note #1. `just test` lib target failed only the four t1 cache tests already on that note; tests/cli was 4582/4582 green. Resolved parent notes: #1 `x foo \` alias by 0a404bec/1557aac1; #2/#3 E0425 query-token imports; #4 search-smoke `note_goto`. Phase note #1 rustfmt follow-up was fixed by 15eadfba.

## Dependencies

- **Blocks:** [bob-cli-sz.2](bob-cli-sz.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sz.1.md) | [bob-cli-sz.1](bob-cli-sz.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a5d1823`](https://github.com/bobs-org/bob-cli/commit/a5d1823bba564352f33ca4586ebe328fd2011e07) | feat(capture)!: move Go To to backslash sigils | [bob-cli-sz.1](bob-cli-sz.1.md) | 2026-12-02 08:29:53 EST |
| bob-cli | [`c4ae66b`](https://github.com/bobs-org/bob-cli/commit/c4ae66b4ccc72e1de3ddcb6767e18731aa652e51) | feat(capture): adopt backslash Go To syntax | [bob-cli-sz.1](bob-cli-sz.1.md) | 2026-12-02 09:30:46 EST |
| bob-cli | [`3136a4c`](https://github.com/bobs-org/bob-cli/commit/3136a4c46a76da97f8c04f5e43e124763b3befd7) | feat(capture)!: move Go To and hash aliases | [bob-cli-sz.1](bob-cli-sz.1.md) | 2026-12-02 11:02:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sz.1--1][1] | Need the phase scope, prior notes, design file, and governing decisions | 1 |
| read-by | [agent:bob-cli-sz.1--3][1] | Need phase scope and current notes before recording verified base failures and closing this bead | 1 |
| read-by | [agent:bob-cli-t1.4][2] | Check whether the clean-base compile error belongs to this active capture Go To phase | 1 |
| read-by | [agent:bob-cli-tk.land][3] | Triage notes on superseded phase sz.1 for bob-cli-tk landing | 1 |
| read-by | [agent:h5][4] | Check phase progress for conflict research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sz.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.h5.md

<!-- sase:referenced-by:end -->
