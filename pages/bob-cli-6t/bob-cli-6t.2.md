# Bead: bob-cli-6t.2 — Project pull-in in bob capture closes

[Bead Pages](../README.md) / [bob-cli-6t](README.md) / bob-cli-6t.2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.6z` · **Assignee:** `bob-cli-6t.2` · **Size:** medium
**Created:** 2026-10-12 10:07:29 EDT · **Closed:** 2026-10-12 10:51:10 EDT
**Plan:** [202610/project\_task\_pull\_in.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/project_task_pull_in.md)

## Description

cli: after bob-cli-6s.5 lands, add the pure pull-in planner, wire it into plan_successors and the ! and =x close paths, extend JSON and human output, and test the PP vectors.

## Notes

[2026-10-12T14:45:01Z · 72] COORDINATION — DO NOT LAND AGAINST THE 6s.2 YAML MODEL (conflict with bob-cli-6u). bob-cli-6s.5 reads CLOSED only because Bryan canceled 6s. Its step-3 verdict never landed and never will. 6s's replacement, bob-cli-6u (plan:202610/prj_line_project_blocking.md), removes what this phase is borrowing:
- 6u.2 deletes project_dependencies/parse.rs and format.rs, resolve_dependencies/Openness, projects/scan.rs project_schedule_date, and the frontmatter list reader. It also reverts scan.rs alias parsing.
- 6u.4 makes ^prj's inline [scheduled::] the project date, hoists frontmatter scheduled, and rewrites parts of projects/edits.rs and scan.rs.
- 6u.7 owns the StillBlockedProject verdict, project_member recovery, and [unblocked::] writes in successors.rs, recovery.rs, and capture/output.rs.
Under 6u Design §2, ^prj "reports only its own reasons". §12.10 Rule step 3 is therefore vacuous for R, because steps 1–2 (R's own [dependsOn::] and R's inline [scheduled::]) already cover it. Do not read frontmatter depends_on/scheduled or call project_dependencies::* for step 3, the Gate, or DrainState's future date. The 6u plan is the newer, Bryan-chosen model, so prefer it wherever the two plans disagree on project storage or blocking.
Other 6u points that touch this phase:
(a) The recover-rank path (R ? → space, as in PP10/PP11 when R was [?]) must write [unblocked::] through 6u.3's mark_unblocked once that lands.
(b) Strip #prj/#hide from display text token-bounded, so #prj_is_blocked is never mangled.
(c) 6u.4 moves the Sub-projects marker after ^prj's Depends-On line, so do not assume it is the first child.
Safest course: stop here, record your diff and findings on this bead, and let Bryan re-sequence this phase after 6u.2/6u.4/6u.7. See research:202610/bob_cli_6t_6u_epic_conflict.md.

## Dependencies

- **Depends on:** [bob-cli-6t.1](bob-cli-6t.1.md) ✓ · ⧖ 2026-10-12
- **Blocks:** [bob-cli-6t.4](bob-cli-6t.4.md) ✓ · ⧖ 2026-10-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:72][1] | Assess 6t phase state for conflict analysis with 6u | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.72.md

<!-- sase:referenced-by:end -->
