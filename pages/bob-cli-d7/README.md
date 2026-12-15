# Bead: bob-cli-d7 — Backlog batch A1: red test gates, double-numbered headings, and stale walk/ref memory

[Bead Pages](../README.md) / bob-cli-d7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.14v](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.14v.md) · **Assignee:** `bob-cli-d7.land`
**Created:** 2026-10-27 14:54:31 EDT · **Closed:** 2026-10-27 16:24:05 EDT
**Plan:** [202610/backlog\_batch\_a1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_a1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/backlog_batch_a1.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:362600ca13c4854b1fed2c18 | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_a1.md

<!-- sase:links:end -->

## Description

The five most important open task beads are resolved: just check is green on apollo and load-tolerant on athena, rendered research PDFs stop double-numbering headings, and the decisions roster and glossary describe today's review walk and reference tasks. The lander then starts the next backlog epic, so the chain continues five beads at a time until no open task beads remain.

## Notes

[2026-10-27T20:01:50Z · bob-cli-d7.land] FOLLOW-UP TRIAGE: bob-cli-d7.4 note #1 and the repeated PROPOSED FOLLOW-UP reference in note #2 describe one distinct pre-existing defect: docs/reference/vault-format.md:171-172 still lists REFERENCES and appends RECURRING out of order. Used sase_new_task; searched tasks across all statuses, swept tasks from the last week, and inspected all 11 in-progress epics. No semantic duplicate or causally related active epic exists; this page predates d7 and is unchanged by its commits. Created small bug task bob-cli-d8, marked ready, with evidence file:explicit:362600ca13c4854b1fed2c18. No proposals declined; no other distinct PROPOSED FOLLOW-UP entries in d7.1-.4.

[2026-10-27T20:04:30Z · bob-cli-d7.land] LAND AUDIT 2026-10-27 at f00854be: Read this epic (initially no notes), all four children and every child note, approved plan backlog_batch_a1, all five original tasks, the four epic commits, actual Lua/catalog/profile/completion/test-support source, and audited memory. Accepted memory changes were confined to the selected walk/ref correction and its generated outputs; the old accepted decision body remains with partial-supersession metadata. Fresh origin/master equals HEAD; no non-epic commits landed since creation or the first epic commit. The shared support additions coexist, catalog section numbers already respect unnumbered, and snapshots omit number-sections. All four phases are closed; 58/5q/6c are closed with evidence, while d6 and 8q still need normal task closes (workers closed only their assigned phases). Added required coordination notes on 3j and b9; b9 remains ready pending macOS evidence. Follow-up triage is recorded separately: one distinct pre-existing docs proposal became ready small bug d8, none declined. epic-symbols d7 reports none; justfile has no symvision recipe. Parent link is null. REMAINING EPIC DEFECT: pandoc execution of the actual new filter shows headings 1. and 2.3.. Topic both suppress numbering for a following Ordinary heading, outside the approved prefix grammar. This comes from f771b196 has_manual_number, which accepts a terminal simple token without required whitespace and permits a leftover trailing dot after stripping punctuation. No new task filed for epic-caused work. Validated tale sase_plan_d7_heading_prefix_closeout.md plans only predicate boundary repair/regressions, remaining gate verification/task records, and concrete same-turn epic closeout; it preserves the required next-backlog-epic proposal after close. Do not close d7 until that tale finishes. No new just check run in this landing turn; existing phase check evidence is preserved and the repair tale requires just check.

[2026-10-27T20:24:05Z · bob-cli-d7.land] Closeout at f00854be+predicate repair. Four phases reviewed and closed: d7.1 snapshot gate (d208c595 shared note-profile package gate for create/diagram/snapshot-store real renders), d7.2 self-numbered headings (f771b196 number_from_top_level + unnumbered-not-unlisted, catalog consistent, snapshots omit number-sections), d7.3 completion load tolerance (f00854be test-only 10000ms deadlines, bounded PTY waits, production unchanged; two athena passes and 5 loaded completion-module runs x116, 0/580; historical baseline 1/1 loaded fail + 0/1 isolated pass, no fresh pre-fix baseline, not a controlled experiment), d7.4 walk/ref memory (afaacab0 authorized decisions:review-walk-is-tiered partial supersession + glossary task-freshness/reference-note/area-note, old body preserved with backlink). Prefix repair: has_manual_number now requires whitespace after N./N) and validates dotted ^\d+(\.\d+)+$ with single optional trailing ./), rejecting bare 1./1), 2.3.., 2..3; 3 new tests, 16/16 section-numbering pass, just lint pass, full cargo test green (3759 lib + 2306 cli, 0 failed). Integration: fetched origin/master, HEAD==origin/master==f00854be, no new commits, no conflicts; memory decisions honored (no other memory edits); support additions coexist. Five tasks: 58 closed + supplemented with boundary evidence, 5q/6c closed with memory evidence, d6 closed (shared gate + 7.52s real render + 0.26s shim skip proof), 8q closed (f00854be + honest baseline + phase checks + full suite). Coordination notes already on 3j and b9; b9 stays ready for macOS. Follow-up: one distinct pre-existing docs defect became ready small bug d8 via /sase_new_task (d7.4 notes 1/2, vault-format.md 171-172 walk order), none declined, no duplicate. epic-symbols none; just symvision has no recipe (absence recorded). Parent null, no ancestor. No force, no wait for commit/CI.

[2026-10-29T02:08:47Z · sase-1ph.land] bob-cli TRUE ON MASTER AGAIN (sase-1ph.land, 2026-10-28). The has_manual_number prefix repair that bob-cli-d7.land note #3 reported was lost at an epic-plan handoff (bob-cli-e0) and never reached bob-cli master. Epic sase-1ph restored it as bob-cli 4005c613 (sase-1ph.4, fix(highlights): recognize manual heading numbers precisely). Bare 1. and 1), 2.3.., and 2..3 are rejected. 1. Evidence, 10) Risks, 2.3, 2.3., and 2.3) are accepted. It adds Pandoc-backed regressions, and bob-cli check f544eca67bbc89bca1a9a06e237ede21 passed with Pandoc 3.1.11.1. The plans-sidecar tale 202610/d7_heading_prefix_closeout.md is now status: done. -P

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-d7.1](bob-cli-d7.1.md) | Skip the snapshot store test when note-profile LaTeX packages are missing | ✓ closed | small | 2026-10-27 | 1 | 1 |
| [bob-cli-d7.2](bob-cli-d7.2.md) | Stop pandoc numbering headings the author already numbered | ✓ closed | medium | 2026-10-27 | 1 | 1 |
| [bob-cli-d7.3](bob-cli-d7.3.md) | Make the completion PTY and zpty tests load-tolerant | ✓ closed | medium | 2026-10-27 | 1 | 1 |
| [bob-cli-d7.4](bob-cli-d7.4.md) | Correct the stale review-walk and reference-task memory | ✓ closed | small | 2026-10-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-d7: Backlog batch A1: red test gates, double-numbered headings, and stale walk/ref memory [closed]"]
    n1["bob-cli-d7.1: Skip the snapshot store test when note-profile LaTeX packages are missing [closed]"]
    n2["bob-cli-d7.2: Stop pandoc numbering headings the author already numbered [closed]"]
    n3["bob-cli-d7.3: Make the completion PTY and zpty tests load-tolerant [closed]"]
    n4["bob-cli-d7.4: Correct the stale review-walk and reference-task memory [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-d7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.1.md) | [bob-cli-d7.1](bob-cli-d7.1.md) | 1 |
| [bbugyi200.athena.bob-cli-d7.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-d7.2/README.md) | [bob-cli-d7.2](bob-cli-d7.2.md) | 1 |
| [bbugyi200.athena.bob-cli-d7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.3.md) | [bob-cli-d7.3](bob-cli-d7.3.md) | 1 |
| [bbugyi200.athena.bob-cli-d7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.4.md) | [bob-cli-d7.4](bob-cli-d7.4.md) | 1 |
| [bbugyi200.athena.bob-cli-d7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.land.md) | [bob-cli-d7](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f771b19`](https://github.com/bobs-org/bob-cli/commit/f771b196562ae6b6f60e4c12a086e4cecc2f02de) | fix(ref): stop pandoc numbering self-numbered Markdown headings | [bob-cli-d7.2](bob-cli-d7.2.md) | 2026-10-27 15:15:23 EDT |
| bob-cli | [`d208c59`](https://github.com/bobs-org/bob-cli/commit/d208c595c7483acb43a4407018a0171fd21df8fc) | fix(tests): gate note-profile snapshot renders by package availability | [bob-cli-d7.1](bob-cli-d7.1.md) | 2026-10-27 15:18:09 EDT |
| bob-cli | [`afaacab`](https://github.com/bobs-org/bob-cli/commit/afaacab0416a7c7cd2aa2f5bd9e0a5667fe7cf02) | docs(memory): record the nine-tier walk and parent-residence refs | [bob-cli-d7.4](bob-cli-d7.4.md) | 2026-10-27 15:31:37 EDT |
| bob-cli | [`f00854b`](https://github.com/bobs-org/bob-cli/commit/f00854be21c20a101dbe4404f98d178fef0f6740) | test(completion): make PTY drivers tolerate load | [bob-cli-d7.3](bob-cli-d7.3.md) | 2026-10-27 15:50:57 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ar--1][1] | Assess whether the active load-tolerance epic causally owns this plugin test flake | 1 |
| read-by | [agent:bob-cli-d7.2][2] | epic context for d7.2 | 1 |
| read-by | [agent:bob-cli-dw.land][3] | Confirm closed before marking its plan done | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ar.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-d7.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
