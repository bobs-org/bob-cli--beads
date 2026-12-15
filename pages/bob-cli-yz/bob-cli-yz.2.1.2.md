# Bead: bob-cli-yz.2.1.2 — The grammar-50 break — %o:\<tag\> lexer, resolver, typed-order splice, wire

[Bead Pages](../README.md) / [bob-cli-yz.2.1](bob-cli-yz.2.1.md) / bob-cli-yz.2.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.2.md) · **Assignee:** `bob-cli-yz.2.1.2` · **Size:** medium
**Created:** 2026-12-15 11:05:37 EST · **Closed:** 2026-12-15 13:06:32 EST
**Plan:** [202612/percent\_o\_grammar\_50.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_grammar_50.md)

## Description

grammar-break: feat(capture)!, GRAMMAR_REVISION 50, one atomic commit. The %o family lexer and retirement forms, the shared four-step resolver, typed-order splice, task_tag_sigil/task_tag spans with hue and tag, need task_tag, the new codes, the Stage-1 Tag row, CLI help plus regenerated reference pages, compatibility and json-outputs contract docs, every existing test migrated, core tests, and bench.

## Notes

[2026-12-15T18:04:04Z · bob-cli-yz.2.1.2] PROPOSED FOLLOW-UP: give strict malformed %o refusals a code — bob capture refuses %oagent, %o;agent, %o:#agent, %off, %on with teaching copy but no "code" (capture-parse reports unknown_directive); grammar 49 invalid task directives carried none either, so a code_for_message mapping (unknown_directive or a dedicated malformed_task_tag) would let clients switch on it

[2026-12-15T18:04:10Z · bob-cli-yz.2.1.2] PROPOSED FOLLOW-UP: possible flake log_history::tests::log_scanner_returns_catalog_without_persisting_during_completion — failed once in a full cargo test --lib run during grammar-break work, passed alone and in the later full just check; not reproduced on base, so confirm with repeated runs before filing a flake bead

[2026-12-15T18:04:15Z · bob-cli-yz.2.1.2] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md sits at its 6000-word reference cap (5999 after grammar 50) — the grammar-50 task-tag contract went mostly into fenced examples plus compatibility.md; docs-and-records or a later docs pass may want to split capture JSON contracts into their own reference page before the next addition

[2026-12-15T18:04:51Z · bob-cli-yz.2.1.2] Verified: just check exit 0 (fmt, clippy gate, every test binary incl. 9942 lib + 5098 cli), just docs-check passes, just docs-gen refreshed docs/reference/cli/capture*.md (grammar 50). Acceptance: capture-parse "Fix it %o:agent" -> grammar 50, task_tag_sigil + task_tag (hue violet, tag #agent), needs []; capture --dry-run "Fix it %o" refuses incomplete_task_tag naming %o:off; capture-parse "Fix it %o" -> needs ["task_tag"] + one info incomplete_task_tag with %o:off rewrite. Byte parity %o:off/%o:agent vs grammar-49 %o/%a pinned in tests/cli/capture/task_tags.rs. bench_capture A/B (release, 15 runs, p50 base->change): parse-plain 7.4->7.4, parse-typed 9.8->10.0, complete-hash 12.3->12.0, complete-colon 168.0->171.7, dry-run-plain 12.0->12.3, dry-run-typed 22.2->22.5 ms. No epic-symbol entries.

[2026-12-15T18:06:32Z · bob-cli-yz.2.1.2] Closed by explicit `sase stitch create -B close` after create_commit landed 485f2589f ("feat(capture)!: replace %o and %a with one %o:<tag> task-tag directive (grammar 50)"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-yz.2.1.2` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-yz.2.1.1](bob-cli-yz.2.1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.2.1.3](bob-cli-yz.2.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.2/README.md) | [bob-cli-yz.2.1.2](bob-cli-yz.2.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`485f258`](https://github.com/bobs-org/bob-cli/commit/485f2589f554ab41f6fe64c0aea3a6f6c5869bd2) | feat(capture)!: replace %o and %a with one %o:\<tag\> task-tag directive (grammar 50) | [bob-cli-yz.2.1.2](bob-cli-yz.2.1.2.md) | 2026-12-15 13:05:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.1][1] | Check sibling's state since it's in progress | 1 |
| read-by | [agent:bob-cli-yz.2.1.2][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-yz.2.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md

<!-- sase:referenced-by:end -->
