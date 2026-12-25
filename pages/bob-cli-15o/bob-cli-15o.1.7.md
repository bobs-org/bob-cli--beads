# Bead: bob-cli-15o.1.7 — Mac preview of the root, and a guard on Return

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.7` · **Size:** medium
**Created:** 2026-12-24 08:42:57 EST · **Closed:** 2026-12-24 16:13:32 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

mac-capture: bob-mac-capture. Preview the root, and never file an answer the draft did not write until its preview has been on screen.

## Notes

[2026-12-24T20:20:38Z · bob-cli-15o.1.7] Work so far (uncommitted in bob-mac-capture until macOS CI passes). GUARD: since a6bb21ca a preview can land inside the analysis, so a fast Return reaches submit() without entering submitAfterLivePreview. The guard therefore sits in submit(): every resumed submit passes returnWaited, and a Return whose key time is older than the preview also stops. A repeat Return is consumed while an unread answer is on screen. ROOT: decoded root, root_problem, roots and missing root; topic code and fixtures removed; fixtures come from bob 5284715ec. BEYOND THE PLAN: the @question/ Record Card drew its list only for choices and area fields, so after the switch a root list would have been active but hidden; it now lists root fields too. VERIFIED ON LINUX: 4074 core tests, lint, script tests, just docs-check. The Mac was offline (ssh timed out), so the panel targets are compiled only by CI.

[2026-12-24T20:20:50Z · bob-cli-15o.1.7] PROPOSED FOLLOW-UP: Return after a failed dry run can still file an unread answer — when the preview itself fails (process error or timeout) there is no question_filed to check, so submit() in CapturePanelModel.swift goes on to the real capture as it does for any draft. Found by reading the code, not reproduced. A fix would retry the preview for a draft that closes a task.

[2026-12-24T20:20:56Z · bob-cli-15o.1.7] PROPOSED FOLLOW-UP: decide whether a preview needs a minimum time on screen before Return files an unread answer — the plan says a Return pressed while the preview is on screen files at once, and previews now settle in about 50-150 ms, so a Return pressed just after the last key can still file an answer nobody had time to read. Implemented as planned; this is a product choice for Bryan.

[2026-12-24T21:09:47Z · bob-cli-15o.1.7--1] macOS CI is green on the uncommitted files (run 51661521376: Build, both test shards, lint, bundle, launch, install). The 11 new tests passed there. The capture-question renders were checked in light and dark. The change lands with this turn; the bead closes once Scripts/macos-ci-check --landed is green.

[2026-12-24T21:13:32Z · bob-cli-15o.1.7--2] Landed in bob-mac-capture as 2e5fd2913682c088d020a103626f2d2a1d6b23fd on origin/master. Scripts/macos-ci-check --landed is green (exit 0): it matched the landed tree 00a6a628 to the pre-commit run 51661521376, which passed build, both test shards, lint, bundle, launch and install, with the 11 new tests. I compared the two trees myself and they are identical. NOT YET FINISHED at close: the landed commit's own master run 51667602566 (scripts job passed, macos job queued), which is the only check of that commit's bundle stamp. NOT DONE: no local scratch type-check and no hands-on use of the panel, because the Mac was offline. The two PROPOSED FOLLOW-UP notes (#2, #3) are still open for triage.

## Dependencies

- **Depends on:** [bob-cli-15o.1.5](bob-cli-15o.1.5.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15o.1.8](bob-cli-15o.1.8.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15o.1.7.md) | [bob-cli-15o.1.7](bob-cli-15o.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@2e5fd29`](https://github.com/bobs-org/bob-mac-capture/commit/2e5fd2913682c088d020a103626f2d2a1d6b23fd) | feat(capture)!: preview the root an answer files under, and guard Return | [bob-cli-15o.1.7](bob-cli-15o.1.7.md) | 2026-12-24 16:10:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15n.4.2--1][1] | Check whether the other Mac preview change landed before landing mine | 1 |
| read-by | [agent:bob-cli-15o.1.7--1][2] | Finish the phase: notes and scope before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.4.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15o.1.7.md

<!-- sase:referenced-by:end -->
