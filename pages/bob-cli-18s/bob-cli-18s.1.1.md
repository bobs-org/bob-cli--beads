# Bead: bob-cli-18s.1.1 — Prove one gtd\_daily agent task by hand

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.1` · **Size:** small
**Created:** 2026-12-27 09:11:41 EST · **Closed:** 2026-12-27 10:08:19 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

## Description

route: create the private gtd project through a gate, mark gtd_daily as a private source, and have Bryan add one summary task by hand to see whether its worker saves the draft.

## Notes

[2026-12-27T14:19:02Z · bob-cli-18s.1.1] Route status, before the project gate: no recent day lacks a summary, so the trial uses 2026-11-17, the newest closed day without one. The trial draft was captured correctly in a scratch vault. gtd_daily is added to bob_sase.private_sources in chezmoi (this turn's commit). SASE creates sidecars only from an interactive terminal, so the gate asks Bryan to paste the create command on apollo and then checks that every repository is private. Still to do: register gtd on athena, chezmoi update on both, trial gate, read the result.

[2026-12-27T14:30:26Z · bob-cli-18s.1.1--1] Route status, before the trial gate: Bryan created gtd; it and all five gtd--* sidecars are private (gh repo view), and `sase bob area-check gtd` passes on athena. gtd is registered on athena with every sidecar resolved. gtd_daily is live in bob_sase.private_sources on athena and apollo (chezmoi ab8b2c2f). `sase bob preview` on athena routes a gtd_daily task to gtd, private, machine athena. Dispatch intake is on. Still to do: Bryan captures the 2026-11-17 trial draft (gate), then read whether its agent saved the summary.

[2026-12-27T14:53:56Z · bob-cli-18s.1.1--2] Trial status: Bryan captured the 2026-11-17 draft. It reached athena and dispatch made bead gtd-1 / agent gtd-1 (project gtd, private, direct mode), queued at 09:51:35 EST. No summary saved yet. Still to do: wait for gtd-1 to finish, then read whether it saved the summary.

[2026-12-27T15:08:19Z · bob-cli-18s.1.1--3] Trial result: it works. A task captured in gtd_daily starts its own agent, and that agent saves the day summary.

Checked on athena: the row for agent gtd-1 says project gtd, visibility private, mode direct. It queued at 09:51:35 EST, ran from 09:55:33 and finished at 09:56:50 with outcome done. `bob periods show 2026-11-17` says summary_state drafted, and 2026/20261117.md has summary, summary_digest and summary_drafted "2026-12-27". The agent followed `bob periods brief`, saved with `bob periods draft`, and did not refuse, so sase-bob needs no exception for vault edits. Vault sync committed the note; the agent committed nothing.

Privacy: gtd and its sidecars are private. No text from the trial is in any public repository pushed since the capture (bob-cli--beads, sase-bob, dotfiles, sase--beads), nor in the public bob-cli--agents, --plans.

For phase chores: a finished summary task ends as review_thin, not as a plain done, because its only output is a frontmatter value.

PROPOSED FOLLOW-UP: SASE has no way to keep one run, or one monitor's output, out of a public agents sidecar. Any commit in an agent hood publishes every run in it. Agents of a public project should not print private note text while checking a private task; a per-run private switch in sase would make that safe.

## Dependencies

- **Blocks:** [bob-cli-18s.1.8](bob-cli-18s.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.1/README.md) | [bob-cli-18s.1.1](bob-cli-18s.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@ab8b2c2`](https://github.com/bbugyi200/dotfiles/commit/ab8b2c2f0cdba46059b295ccf683815ee84d57c3) | chore(bob): keep gtd\_daily tasks out of public projects | [bob-cli-18s.1.1](bob-cli-18s.1.1.md) | 2026-12-27 09:20:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.1.md

<!-- sase:referenced-by:end -->
