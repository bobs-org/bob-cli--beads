# Bead: bob-cli-sd.4.1 — Shared dependent-move planner

[Bead Pages](../README.md) / [bob-cli-sd.4](bob-cli-sd.4.md) / bob-cli-sd.4.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.md) · **Assignee:** `bob-cli-sd.4.1.land`
**Created:** 2026-11-30 14:09:29 EST
**Plan:** [202611/shared\_dependent\_move\_planner.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/shared_dependent_move_planner.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/shared_dependent_move_planner.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/shared_dependent_move_planner.md

<!-- sase:links:end -->

## Description

Complete bob-cli-sd.4 with a pure shared dependency-move engine, byte-identical merge behavior, moving-label policies, and passing rule vectors.

## Notes

[2026-12-01T03:09:12Z · bob-cli-sd.4.1.land] LANDING REVIEW / FOLLOW-UP TRIAGE: Reviewed every note on bob-cli-sd.4.1.1, .2, and .3, both approved plans, accepted research, governing decisions, and source/commits 72661824, a831177c, 7c1e3a18. Zero PROPOSED FOLLOW-UP entries: no unrelated proposal to file, corroborate, or decline. Intervening tick gating b54acddf, cache 4585fac7, and documentation changes need no new consumer in this pure staged planner; earlier reconcile snapshot changes 883e4d53 are preserved. Merge adapter still uses MERGE and retains MG21 timing. DISCOVERED ISSUE: epic-owned contract gaps reproduced with tool run 7295ac085ab8218bdecd446c49608232 (cargo test --lib landing_probe -- --nocapture, exit 101): two identical idless stays report [1,1] instead of [1,3]; two identical malformed idless dependents collapse to one stay/warning; plain-link absorption leaves the matching LINKED FROM mirror; childless MOVED insertion overrides the canonical tab with two spaces. Exact temporary reproduction source: [landing\_probe.rs] . These are remaining epic work, not new task beads. A medium tale will fix them and perform this epic's normal close, plan status update, and parent phase bob-cli-sd.4 close. Both epic-symbol audits are empty; no symvision recipe currently exists. Epic and parent phase remain open pending repairs.

[2026-12-01T03:11:19Z · bob-cli-sd.4.1.land] LANDING EVIDENCE / FINAL TRIAGE: Existing shared-planner tests passed 29/29 including all 23 rule vectors (ToolRun ea7d045b582e324599203736bf2df338); merge regressions passed 68/68 including the byte-exact extraction fixture (953d03807621a0707cde6eb18dd224ff). All four new probes failed as expected in 7295ac085ab8218bdecd446c49608232. Temporary probe source/module were removed; production tree is unchanged. Final just check is required after repair. Zero child PROPOSED FOLLOW-UP entries. Saving the probe attachment exposed an unrelated SASE outbox error: invalid SASE project name bobs-org/bob-cli after upload store unavailable. Used sase_new_task, searched all statuses/types and the last week, reviewed active epic scopes, found no duplicate or causal epic, and filed bug bob-cli-sj size large for investigation. This is outside the epic; the repair tale embeds the fixtures and needs no attachment download. No proposal declined or left untriaged. Tale closes bob-cli-sd.4.1 and only its parent phase bob-cli-sd.4 after repairs and verification.

## Attachments

- 🌐 landing\_probe.rs · text/x-rust · 2.70508 KiB

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.land.md) | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`713503d`](https://github.com/bobs-org/bob-cli/commit/713503d335a3a17f161231276220ab8f67e288e9) | fix(dependent-moves): repair stayed reports, inverse mirrors, and canonical indent | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 2026-11-30 22:59:40 EST |
| bob-cli | [`c207dda`](https://github.com/bobs-org/bob-cli/commit/c207dda5f5ada0225c9abc13722a2236d1634651) | fix(completion): suppress vault-cache writes during completion providers | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 2026-11-30 23:17:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.4.1.2][1] | parent epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md

<!-- sase:referenced-by:end -->
