# Bead: bob-cli-yz.2.1.4 — Guide docs and the %o:\<tag\> decision record

[Bead Pages](../README.md) / [bob-cli-yz.2.1](bob-cli-yz.2.1.md) / bob-cli-yz.2.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.2.md) · **Assignee:** `bob-cli-yz.2.1.4` · **Size:** medium
**Created:** 2026-12-15 11:05:38 EST · **Closed:** 2026-12-15 15:02:33 EST
**Plan:** [202612/percent\_o\_grammar\_50.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_grammar_50.md)

## Description

docs-and-records: docs/capture.md (Directives table, a Tags (%o:) section, grammar log), the one %o:<tag> card in docs/reference/capture-syntax.md, search smoke, records.md, task-status-hooks.md, and a sweep of every remaining %a / bare-%o mention; then, through /sase_memory_write, the authorized strand decisions:capture-percent-o-tags-tasks and the superseded-in-part mark on decisions:capture-percent-o-writes-off, then sase memory init.

## Notes

[2026-12-15T20:02:14Z · bob-cli-yz.2.1.4] PROPOSED FOLLOW-UP: %offclock refuses "invalid: write `%o:<tag>`" with no rewrite, while %o:offclock rewrites to %o:off and %off rewrites to %o:off — teach %offclock (and %off-clock/%untracked if they lex) with the same %o:off rewrite

[2026-12-15T20:02:19Z · bob-cli-yz.2.1.4] PROPOSED FOLLOW-UP: strict same-line duplicate copy is wrong — `Fix it %o:agent %o:AGENT` says "a directive (%o:AGENT) may appear on only one line of the capture; found a second one" though both are on one line (editor says duplicate_capture_marker with tag copy); fold into the grammar-break/coverage code_for_message follow-up

[2026-12-15T20:02:33Z · bob-cli-yz.2.1.4] docs(capture) + memory record. docs/capture.md: new "Tags (%o:)" section {#tags} (six-tag built-in catalog with groups, case-insensitive canonical spelling, typed order across edges, new-task-only shapes, clock/agent/ungrouped conflicts incl. typed line tags, agent-signer refusal, misplaced_task_tag guard, refusal/rewrite table for every token-table form, Bob-owned list, gtd/pre/post lead-slot caveat, "until then, type the full name" line for yz.3/yz.4), Contents entry, Directives table (one %o:<tag> row + incomplete %o/%o: and retired %a rows), malformed-forms prose, grammar-50 log entry, %-menu Tag row text, and every %o/%a mention. capture-syntax.md: %o and %a cards merged into one %o:<tag> card {#percent-tag} with preserved #percent-offclock/#percent-agent anchors. search_smoke.yml: %o, %o:, %o:<tag> -> #percent-tag. pomodoro-homes.md fixed; records.md and task-status-hooks.md had no %a/bare-%o mention. Every documented behavior was checked against the grammar-50 binary (capture-parse, capture-complete, dry run). The sweep now hits only history (grammar 37/49 log entries), strftime %a, json-outputs grammar-50 examples, and generated/immutable decision pages. Memory: added decisions:capture-percent-o-tags-tasks (why taken from the research report rulings; evidence 485f2589f/4f3a34d05/ab27442d4) and marked decisions:capture-percent-o-writes-off superseded-in-part with superseded_by and a back-link; sase memory read shows the mark; sase memory init + just docs-gen regenerated AGENTS.md/CLAUDE.md/decisions roster/docs/develop/decisions.md. just docs-check exit 0 (all gates; capture-syntax.md kept under its 6000-word budget). cargo test docs_reference passes. No Rust changes; no epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-yz.2.1.3](bob-cli-yz.2.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.2.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.4/README.md) | [bob-cli-yz.2.1.4](bob-cli-yz.2.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c58ec2e`](https://github.com/bobs-org/bob-cli/commit/c58ec2e33c86f663b3991cfffaf1a3ceb3169bad) | docs(capture): document the %o:\<tag\> directive and record its decision | [bob-cli-yz.2.1.4](bob-cli-yz.2.1.4.md) | 2026-12-15 15:03:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-yz.2.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md

<!-- sase:referenced-by:end -->
