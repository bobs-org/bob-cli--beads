# Bead: bob-cli-t1.14 — Mac acceptance, session gate verdict, and the latency decision record

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.14

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.14` · **Size:** medium
**Created:** 2026-12-02 09:13:16 EST · **Closed:** 2026-12-03 03:20:40 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

accept: rerun the benchmark and the signpost report on the Mac against the baselines, freeze the budgets in the runbook, and give the warm-session gate a verdict as a proposed follow-up. Per latency_record, write the capture-keystrokes-have-latency-budgets decisions record with the measured evidence, and regenerate the docs decisions page.

## Notes

[2026-12-03T08:20:14Z · bob-cli-t1.14] PROPOSED FOLLOW-UP: Session gate NOT met — propose warm read-only bob capture-session --stdio. capture-related athena floor 302/316ms still ~6x over the 50ms gate after the related phase; vault-scale picker first-open ([[ 697/739ms, ~/& 126-136ms, +/:/ 138-152ms athena floors) still over the 100ms budget; the remainder is per-process setup (vault walk, stat, cache decode) per spawn, which is exactly the plan-specified condition for the warm-session escalation behind a new decision partly superseding the thin-client daemon alternative.

[2026-12-03T08:20:21Z · bob-cli-t1.14] PROPOSED FOLLOW-UP: Mac acceptance owed — rerun scripts/dev/bench_capture on mac over Tailscale SSH against the landed master SHA (build from a scratch rsync copy, never Bryan checkout or ~/.cargo/bin/bob) plus Scripts/capture-perf-report in-app signpost run; ask Bryan via sase_questions to install the exact-SHA app build and type the scripted drafts. Mac was unreachable during accept (ssh timeout, no roost on athena); athena floors are recorded in the runbook Accept section but never substitute for Mac p95.

[2026-12-03T08:20:25Z · bob-cli-t1.14] PROPOSED FOLLOW-UP: just docs-check lint fails 5 errors on the clean base tree too (word-budget overages in untouched reference/plugin pages); already noted on bob-cli-t6.4/t6.7 beads — no action for this phase.

[2026-12-03T08:20:40Z · bob-cli-t1.14] Accept done on athena: release A/B old-vs-master (22 lanes scripted + 3 date-fragile lanes with DATE=2026-12-02) byte-identical except pre-epic backslash-GoTo rewrite-alias change; parse-after-commit 2.44s->11ms, routed dry-run 1.19s->18ms, link 276->59ms, start 189->24ms. Runbook budgets frozen with Accept section; decisions:capture-keystrokes-have-latency-budgets written, sase memory init + docs-gen clean, decisions.md regenerated. Verified: bench self-test 9/9 OK; docs-check 5-error lint fails identically on clean base (pre-existing word budgets, tracked on t6 beads). Session-gate verdict (NOT met, warm-session proposal) + Mac re-run owed recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [bob-cli-t1.1](bob-cli-t1.1.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.10](bob-cli-t1.10.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.11](bob-cli-t1.11.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.12](bob-cli-t1.12.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.13](bob-cli-t1.13.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.2](bob-cli-t1.2.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.3](bob-cli-t1.3.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.4](bob-cli-t1.4.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.5](bob-cli-t1.5.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.6](bob-cli-t1.6.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.7](bob-cli-t1.7.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.8](bob-cli-t1.8.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.9](bob-cli-t1.9.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.14/README.md) | [bob-cli-t1.14](bob-cli-t1.14.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5498b5f`](https://github.com/bobs-org/bob-cli/commit/5498b5f0118b2d69e6acfd535a2feda809a706fb) | docs(capture): freeze keystroke latency budgets and record latency decision | [bob-cli-t1.14](bob-cli-t1.14.md) | 2026-12-03 03:21:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.14][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.14/README.md

<!-- sase:referenced-by:end -->
