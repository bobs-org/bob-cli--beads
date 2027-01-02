# Bead: bob-cli-1bq.1.11 — Turning a pair on and off, and the tick step

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.11` · **Size:** medium
**Created:** 2026-12-31 13:25:48 EST · **Closed:** 2027-01-01 16:30:20 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

enable: in bob-cli, add bob ideas enable and disable with previews, and run the sync as a bob tick step between tasks and tidy.

## Notes

[2027-01-01T21:27:51Z · bob-cli-1bq.1.11] For the settings phase: `bob ideas enable|disable NOTE -n -f json` gives counts.moves, counts.files, switch{owner,idea_note,on,key,note}, and cannot_apply{code,message,hint} on a machine that may not move tasks. Refusals (name_taken, project_closed, tasks_left, ...) exit 1 with error. A disabled idea note that has other text is kept with its type, so check reports one_way until it is deleted or enable adopts it.

[2027-01-01T21:28:34Z · bob-cli-1bq.1.11] Verified: sase tool run check green on the final tree (run 018356c8ca361243878b108c6ef8423d); just docs-check green; no epic symbols. CLI tests cover preview, enable, rerun, unfinished start, kill after each write, refusals, disable, kept note, and machine guard; tick tests cover order, both skips, and the brake. Read-only preview on the real vault (apollo): bob would move 73 tasks; sase is refused because sase_ideas.md is a notebook. No vault note was changed.

[2027-01-01T21:30:20Z · bob-cli-1bq.1.11] Closed by explicit `sase stitch create -B close` after create_commit landed 43b3eedd9 ("feat(idea-notes): turn a pair on and off, and sync it from bob tick"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-1bq.1.11` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-1bq.1.10](bob-cli-1bq.1.10.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.13](bob-cli-1bq.1.13.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.7](bob-cli-1bq.1.7.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.8](bob-cli-1bq.1.8.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.9](bob-cli-1bq.1.9.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.11/README.md) | [bob-cli-1bq.1.11](bob-cli-1bq.1.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`43b3eed`](https://github.com/bobs-org/bob-cli/commit/43b3eedd9280ae43977036084ee3d6a3499f6405) | feat(idea-notes): turn a pair on and off, and sync it from bob tick | [bob-cli-1bq.1.11](bob-cli-1bq.1.11.md) | 2027-01-01 16:29:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.11][1] | check for changes before closing | 2 |
| read-by | [agent:bob-cli-1bq.1.12][2] | See whether the mover fixes group headings and due rule | 1 |
| read-by | [agent:bob-cli-1bq.1.14][3] | See sibling phase notes before drilling | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
