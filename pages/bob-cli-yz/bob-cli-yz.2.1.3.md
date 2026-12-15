# Bead: bob-cli-yz.2.1.3 — Edge-case coverage and the mixed-order guard

[Bead Pages](../README.md) / [bob-cli-yz.2.1](bob-cli-yz.2.1.md) / bob-cli-yz.2.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.2.md) · **Assignee:** `bob-cli-yz.2.1.3` · **Size:** medium
**Created:** 2026-12-15 11:05:38 EST · **Closed:** 2026-12-15 14:41:56 EST
**Plan:** [202612/percent\_o\_grammar\_50.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_grammar_50.md)

## Description

coverage-and-guard: test(capture) plus feat(capture). CLI-level coverage of every token-table row and the edge cases (UTF-8 after emoji, CRLF, nested / tags with a constructed catalog, escaped and mid-line forms, template-row rollback, conflict matrix, agent signer, capture-parse payloads), and the diagnostics-only "put the tag directive last" guard (descope freely). Bench the parse lane.

## Notes

[2026-12-15T19:11:27Z · bob-cli-yz.2.1.3] PROPOSED FOLLOW-UP: capture-parse never reports the strict existing-task shape refusal for %o:<tag> — `@cash:bench %o:agent` (pomodoro_link) and `@cash+bench Note %o:agent` (sub_bullet) show task_tag spans and no diagnostic while bob capture refuses; pre-existing (grammar 49 %o/%a did the same), so editor/strict parity needs the shape step in the editor line layer

[2026-12-15T19:11:33Z · bob-cli-yz.2.1.3] PROPOSED FOLLOW-UP: strict same-line duplicate `Fix it %o:hide %o:Hide` refuses with no "code" (editor says duplicate_capture_marker) — same gap as grammar-break note #1 (strict malformed %o refusals carry no code); one code_for_message pass could cover both

[2026-12-15T19:11:38Z · bob-cli-yz.2.1.3] PROPOSED FOLLOW-UP: clock tag_conflict copy names #off when the line typed a deprecated spelling — `Fix #untracked it %o:on` says "but `#off` makes it off-clock", while the duplicate copy names the typed `#offclock`; name the typed spelling in both

[2026-12-15T19:11:44Z · bob-cli-yz.2.1.3] PROPOSED FOLLOW-UP: mixed-order guard covers the trailing edge only — `#off %o:agent Review` (reserved tags before a leading %o:) stays silent prose; descoped here, add a leading-edge arm if it shows up in practice

[2026-12-15T19:11:49Z · bob-cli-yz.2.1.3] PROPOSED FOLLOW-UP: template-row diagnostic `range` still spans the whole quoted field (map_instance_range in capture_parse.rs); rewrites now splice inside the quotes, so the range could narrow the same way

[2026-12-15T19:11:54Z · bob-cli-yz.2.1.3] For docs-and-records (bob-cli-yz.2.1.4): the mixed-order guard LANDED — code misplaced_task_tag. A %o:<tag> that stays task text only because raw reserved tags (#off/#on/deprecated clock spellings/agent family) follow it, e.g. `Review %o:agent #off`, refuses on capture-parse, dry run, and commit; the rewrite moves every such token on the line past the last reserved tag in typed order (`Review #off %o:agent`). Trailing edge only. json-outputs.md has an example + the code; compatibility.md grammar-50 entry names it; docs/capture.md still needs it.

[2026-12-15T19:12:06Z · bob-cli-yz.2.1.3] Verified: just check exit 0 (fmt, clippy gate, every test binary: 9949 lib + 5110 cli passed, 0 failed) and just docs-check passed (json-outputs.md stays at 5999 words). Coverage: tests/cli/capture/task_tags.rs pins a full capture-parse snapshot for every token-table row (spans, hue/tag, needs, diagnostics, rewrites) with strict agreement, UTF-8 offsets after emoji/é titles, CRLF items, escaped/mid-line/50%o:x/code-span literals, template-row rollback (vault bytes unchanged on dry run and commit), the full typed-line-tag conflict matrix incl. deprecated aliases, #hide, code-span/link/wikilink/longer-name immunity, existing-task and child-line refusals, and the guard; unit tests cover a constructed catalog with nested area/sub-tag through CaptureParseOptions/EditorParseOptions and the capture-parse wire. Guard: misplaced_task_tag on all three surfaces. Also fixed a pre-existing capture-parse bug: a rewrite inside a quoted template row (e.g. %s:3, %o;agent) spliced over the whole quoted field; it now lands inside the quotes, and escaped fields drop the rewrite. bench_capture A/B release, 15 runs, p50 base 485f2589f -> change: parse-plain 7.6->7.6, parse-typed 10.4->10.0, complete-hash 12.3->12.1, dry-run-plain 13.0->12.5, dry-run-typed 23.6->23.6 ms. No epic-symbol entries.

[2026-12-15T19:39:57Z · bob-cli-yz.2.1.3] Recovered: the first run (workflow tmp_261215_130728) had its final declaration accepted, but the host commit finalizer then failed with "unreadable_bead_status" and the workspace was reset (tracked edits discarded; only the untracked unit-test file survived in a stash). This run replayed that session's recorded edit commands on 36c7ed81c (which touches none of these files), matched its diff stat and file list exactly, and the stashed test file byte for byte. It also fixed one defect: refuse_misplaced_task_tag had been inserted under parse_capture_item_members's doc comment in draft.rs. Re-verified on 36c7ed81c: just check exit 0 (9962 lib + 5110 cli passed, 0 failed); just docs-check passed; no epic-symbol entries.

[2026-12-15T19:40:03Z · bob-cli-yz.2.1.3] PROPOSED FOLLOW-UP: (sase host) a commit-finalizer failure after an accepted declaration loses the agent's work — the tmp_261215_130728 run failed with "unreadable_bead_status: the assigned bead status could not be read; close is refused", then the workspace was reset with tracked edits discarded and only untracked files stashed; the finalizer should retry the transient bead read or keep the full diff (tracked included) recoverable

[2026-12-15T19:41:56Z · bob-cli-yz.2.1.3] Closed by explicit `sase stitch create -B close` after create_commit landed ab27442d4 ("feat(capture): guard misplaced %o:<tag> directives and cover grammar-50 task-tag edges"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-yz.2.1.3` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-yz.2.1.2](bob-cli-yz.2.1.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.2.1.4](bob-cli-yz.2.1.4.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.3/README.md) | [bob-cli-yz.2.1.3](bob-cli-yz.2.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ab27442`](https://github.com/bobs-org/bob-cli/commit/ab27442d45c423d28ebc0dcc1a07b302e38049f5) | feat(capture): guard misplaced %o:\<tag\> directives and cover grammar-50 task-tag edges | [bob-cli-yz.2.1.3](bob-cli-yz.2.1.3.md) | 2026-12-15 14:41:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.2][1] | Sibling is in_progress though it depends on my phase; check whether it did anything | 1 |
| read-by | [agent:bob-cli-yz.2.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-yz.2.1.4][3] | Check whether the mixed-order guard landed and any notes | 1 |
| read-by | [agent:bob-cli-yz.2.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md

<!-- sase:referenced-by:end -->
