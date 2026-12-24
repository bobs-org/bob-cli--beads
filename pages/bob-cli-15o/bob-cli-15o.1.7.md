# Bead: bob-cli-15o.1.7 — Mac preview of the root, and a guard on Return

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.7` · **Size:** medium
**Created:** 2026-12-24 08:42:57 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

mac-capture: bob-mac-capture. Preview the root, and never file an answer the draft did not write until its preview has been on screen.

## Notes

[2026-12-24T20:20:38Z · bob-cli-15o.1.7] Work so far (uncommitted in bob-mac-capture until macOS CI passes). GUARD: since a6bb21ca a preview can land inside the analysis, so a fast Return reaches submit() without entering submitAfterLivePreview. The guard therefore sits in submit(): every resumed submit passes returnWaited, and a Return whose key time is older than the preview also stops. A repeat Return is consumed while an unread answer is on screen. ROOT: decoded root, root_problem, roots and missing root; topic code and fixtures removed; fixtures come from bob 5284715ec. BEYOND THE PLAN: the @question/ Record Card drew its list only for choices and area fields, so after the switch a root list would have been active but hidden; it now lists root fields too. VERIFIED ON LINUX: 4074 core tests, lint, script tests, just docs-check. The Mac was offline (ssh timed out), so the panel targets are compiled only by CI.

[2026-12-24T20:20:50Z · bob-cli-15o.1.7] PROPOSED FOLLOW-UP: Return after a failed dry run can still file an unread answer — when the preview itself fails (process error or timeout) there is no question_filed to check, so submit() in CapturePanelModel.swift goes on to the real capture as it does for any draft. Found by reading the code, not reproduced. A fix would retry the preview for a draft that closes a task.

[2026-12-24T20:20:56Z · bob-cli-15o.1.7] PROPOSED FOLLOW-UP: decide whether a preview needs a minimum time on screen before Return files an unread answer — the plan says a Return pressed while the preview is on screen files at once, and previews now settle in about 50-150 ms, so a Return pressed just after the last key can still file an answer nobody had time to read. Implemented as planned; this is a product choice for Bryan.

## Dependencies

- **Depends on:** [bob-cli-15o.1.5](bob-cli-15o.1.5.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15o.1.8](bob-cli-15o.1.8.md) ◐ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.7/README.md) | [bob-cli-15o.1.7](bob-cli-15o.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15n.4.2--1][1] | Check whether the other Mac preview change landed before landing mine | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.4.2.md

<!-- sase:referenced-by:end -->
