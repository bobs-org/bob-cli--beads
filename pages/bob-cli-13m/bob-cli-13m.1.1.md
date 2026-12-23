# Bead: bob-cli-13m.1.1 — \`%c!\` saves clipboard text as a file

[Bead Pages](../README.md) / [bob-cli-13m.1](bob-cli-13m.1.md) / bob-cli-13m.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.1` · **Size:** medium
**Created:** 2026-12-22 14:48:44 EST · **Closed:** 2026-12-22 16:03:49 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

## Description

file-clips: share the clip parser and add the file modifier, menu row and snippet previews in bob-cli.

## Notes

[2026-12-22T21:03:27Z · bob-cli-13m.1.1] PROPOSED FOLLOW-UP: docs/reference/capture-syntax.md sits at its 6,000-word lint cap — any later clip phase that adds words there fails `just docs-check` until it trims or moves text; this phase kept `%c!` to one table cell and one sentence and put the contract in docs/capture.md.

[2026-12-22T21:03:32Z · bob-cli-13m.1.1] PROPOSED FOLLOW-UP: scripts/dev/bench_capture aborts on the live vault when vault-sync commits mid-run — its Git-status guard cannot tell an outside commit from a write by the benchmarked command. Benching a `git clone --depth 1` of the vault avoided it; the script could offer that snapshot itself.

[2026-12-22T21:03:38Z · bob-cli-13m.1.1] PROPOSED FOLLOW-UP: `bob capture-templates save` accepts a draft with a clipboard directive (`Log {0} %c %t`) although `bob capture` always refuses it with template_clipboard — same on the base build, so not caused by this phase; `%c!` behaves the same way.

[2026-12-22T21:03:49Z · bob-cli-13m.1.1] Added `%c!` / `%c<N>!` (grammar 55): one shared clip-token parser, fenced file/clip-*.md snippets, additive snippet_preview, and the As a file menu row. Verified on the final source: cargo fmt and just lint clean; full workspace tests pass (lib 10823, cli 5425, remaining 48 test targets, doctests); just check-scripts, just docs-gen and just docs-check pass. The placement matrix runs every accepted and refused %c draft again as %c!; 15 dedicated CLI tests cover paths, lists, columns, embedded fences, counted and mixed clips, reuse, rollback, preview limits, menu rows, escapes, flags and templates. A/B latency against the clean base build (15 runs, vault snapshot), p50 ms base -> new: rewrite-alias 5.1 -> 5.2, parse-plain 7.2 -> 7.2, complete-hash 11.5 -> 11.6, complete-percent 10.2 -> 10.3, complete-clip 9.4 -> 9.9, dry-run-plain 11.9 -> 11.7, dry-run-routed 24.0 -> 24.3; p95 stayed within 20% on every lane. Also fixed two older bugs in the touched code: a mid-line %c was dropped from notebook child lines, and the x= link-tail rewrite used the wrong offset when its item was not first.

## Dependencies

- **Blocks:** [bob-cli-13m.1.2](bob-cli-13m.1.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.1/README.md) | [bob-cli-13m.1.1](bob-cli-13m.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`57785aa`](https://github.com/bobs-org/bob-cli/commit/57785aaea8cf697d4e4d23c81cf11fd395e2427a) | feat(capture): save clipboard text as a file with \`%c!\` | [bob-cli-13m.1.1](bob-cli-13m.1.1.md) | 2026-12-22 16:04:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13m.1.1][1] | Check phase notes and state before closing | 2 |
| read-by | [agent:bob-cli-13m.1.2][2] | See what the prior phase landed and noted | 1 |
| read-by | [agent:bob-cli-13m.1.3][3] | What the file phase landed and noted | 2 |
| read-by | [agent:bob-cli-13m.1.4][4] | See what earlier phases landed and noted | 3 |
| read-by | [agent:bob-cli-13m.1.7][5] | Evidence commits and verified behavior for the decision record | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
