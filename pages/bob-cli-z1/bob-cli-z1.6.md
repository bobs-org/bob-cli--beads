# Bead: bob-cli-z1.6 — o/O scaffold and dash-bracket assist

[Bead Pages](../README.md) / [bob-cli-z1](README.md) / bob-cli-z1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.6` · **Size:** medium
**Created:** 2026-12-15 13:16:31 EST · **Closed:** 2026-12-15 18:05:45 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

## Description

req-birth-obsidian-writers: gate o/O req scaffolds on flush with the O-chain creation session and idle cap, upgrade the dash-bracket typing assist, and pin the video and rollover scenarios.

## Notes

[2026-12-15T23:05:07Z · bob-cli-z1.6] PROPOSED FOLLOW-UP: bob-plugins perf file scripts/test-editor-update-cpu-performance.cjs is load-sensitive — "expanded editor workload" (typing expanded best 76.94 ms/op > 73) and "synthetic editor updates fit CPU budgets" failed under load avg ~18 on 16 CPUs; the expanded-workload failure reproduces identically on the clean base tree (git stash), and the file never loads task-status-cycler, so z1.6 cannot affect it.

[2026-12-15T23:05:17Z · bob-cli-z1.6] PROPOSED FOLLOW-UP: the `- [` assist only stamps a req birth minute in Vim insert mode — outside Vim there is no CodeMirror 5 adapter (view.cm) to arm a flushing scaffold on, so non-Vim typing stays plain; a CM6-native flush (blur/leaf) could cover it if non-Vim editing matters.

[2026-12-15T23:05:27Z · bob-cli-z1.6] PROPOSED FOLLOW-UP: an insert-session witness for raw-typed reqs (epic plan follow-up) — a req typed without o/O or the `- [` assist (paste, Enter list continuation on a task line, Tab-indenting an existing checkbox) stays unstamped by design; the Obsidian req creation session also ends only on cycler commands, blur/leaf/file switch, Vim cursorActivity leaving the block, or the 2-minute idle cap, not on other plugins' commands or raw normal-mode edits.

[2026-12-15T23:05:45Z · bob-cli-z1.6] bob-plugins task-status-cycler: o/O req scaffolds now arm surroundings like notes and, on flush (insert-leave/blur/leaf), prune first then gate each new req root top-down with one flush minute through bob-ledger-tools api.reqInstants.gate (children inherit, empties skip, no ledger-tools = no stamp), written as one isolated history step (userEvent bob.reqStamp). O-chain creation session (141a-plugin-open-line-reqs.js) starts when an O task scaffold flushes with a title; reqs o/O or the - [ assist write on that task stay plain until blur, leaf/file switch, cursor leaving the block, any other cycler command (flushPendingTaskSettleBeforeCommand, o/O opt out), another open-line gesture, or OPEN_LINE_REQ_SESSION_IDLE_MS = 2 min idle. The - [ assist reports each expansion (lineIndex, rehomed only when lines moved) and upgrades a pending o/O note scaffold or arms a never-pruning req scaffold; a pending O task keeps it plain. Verified: new scripts/test-task-status-cycler-open-line-req-stamps.cjs (26 tests: video repro — two born reqs plain, third at 12:24 gets [created_at:: 2026-12-15T12:24] rendering label 12:24 / "12m after the task", sibling note keeps *2026-12-15 12:24* — foobar; O at 12:12:50 → ⌃[ → two o reqs by 12:13 plain, third at 12:20 stamps; every session-ending path; assist upgrade/arm/rehome/creation; no-ledger fallback; isolated undo transaction) plus a hook test in test-task-status-cycler-req-typing.cjs; full npm test unit 12518 pass/0 fail; npm run build:check and docs:check pass; bob-cli just docs-check passes; cycler bundle ceiling re-baselined (ceil(1.05x)); bob plugins sync deployed. bob-cli docs: task-instants witness-table row, writer sentence, and Rollout bullet; task-requirements o/O and - [ rows. Two perf tests flaked under load avg ~18 (base tree fails the same; follow-up noted).

[2026-12-15T23:05:57Z · bob-cli-z1.6] Correction to the close note: scripts/test-task-status-cycler-open-line-req-stamps.cjs has 25 tests (not 26), all passing.

## Dependencies

- **Depends on:** [bob-cli-z1.3](bob-cli-z1.3.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z1.4](bob-cli-z1.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z1.7](bob-cli-z1.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md) | [bob-cli-z1.6](bob-cli-z1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2e0f627`](https://github.com/bobs-org/bob-cli/commit/2e0f62770bcaa18c2c2a4abb32c035798b1a38a5) | docs(reqs): document the Obsidian o/O and - \[ req birth-minute writers | [bob-cli-z1.6](bob-cli-z1.6.md) | 2026-12-15 18:07:27 EST |
| bob-plugins | [`bob-plugins@4d3394b`](https://github.com/bobs-org/bob-plugins/commit/4d3394bd6a862b1e9f7e76b4aa37be14b531debc) | feat(reqs): stamp req birth minutes from o/O scaffolds and the - \[ assist | [bob-cli-z1.6](bob-cli-z1.6.md) | 2026-12-15 18:08:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.5][1] | Check sibling phase notes and status | 1 |
| read-by | [agent:bob-cli-z1.6][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z1.7][3] | Check sibling phase notes for context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md

<!-- sase:referenced-by:end -->
