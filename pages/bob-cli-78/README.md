# Bead: bob-cli-78 — Sub-project cascade for project blocking and the project pull-in

[Bead Pages](../README.md) / bob-cli-78

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.71` · **Assignee:** `bob-cli-78.land`
**Created:** 2026-10-13 03:14:27 EDT · **Closed:** 2026-10-13 07:52:03 EDT
**Plan:** [202610/subproject\_cascade.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/subproject_cascade.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/subproject_cascade.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-79][2] | Reported on this epic's note #1 (screenshot); diagnosed during its landing as pre-existing, not caused by the cascade |
| related | [bead:bob-cli-7a][3] | Follow-up proposed by every phase of this epic (memory_glossary=no) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/subproject_cascade.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-79/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7a/README.md

<!-- sase:links:end -->

## Description

A blocked project's sub-projects (project notes whose `parent:` names it, recursively) are Blocked too: their `^prj` and every open resident are `[?]` and tagged `#prj_is_blocked`. `bob task reconcile` derives this and reverses it when the ancestor's reasons clear. The Task Card (Ctrl+Shift+P) applies and reverses it in the same gesture. Every other engine reads a tagged `^prj` as an inherited reason, so nothing links, recovers, or pulls in a cascade-blocked task. Closing a sub-project's `^prj` that leaves its parent with no open work pulls the parent's `^prj` in as Next (§12.10 trigger (c)), both in bob capture and in Obsidian.

## Notes

[2026-10-13T10:11:59Z · bryanbugyi34@gmail.com] I'm receiving errors when promoting tasks to projects now: See 🔒 20261013\_061115.png for an example.

[2026-10-13T10:39:54Z · bob-cli-78.land] LANDING TRIAGE (bob-cli-78.land): (1) glossary:project-task update, proposed by all phases .1-.8 (memory_glossary=no) -> created bob-cli-7a (memory, small). (2) bob-cli-6m percent-listen CLI failures (.1/.2/.3/.4) -> already tracked by bob-cli-6m (+8); not re-run by the lander, so no +1. (3) bob-plugins clean-base npm failures (.5/.6/.7): 6v unblocked-glyph x4 and 6w Keep counts once reproduced by the lander on master+restored nav -> +1 on bob-cli-6v and bob-cli-6w; 3w stage-ranker timing flake did not reproduce here, already tracked by bob-cli-3w, no new bead. (4) Bryan's note #1 promotion error 'project anchors could not be persisted' -> NOT caused by this epic: the conversion/anchor path is untouched by 53ec2eb/5d6392e and a harness repro of his exact case fails identically on nav 2.13.0, 2.29.0 and 2.30.0 whenever a frontmatter write (bob-project-tasks' 250 ms debounced task_count update) lands between the seed and anchor writes -> created bob-cli-79 (bug, medium). (5) Rollout note #1 'plugin sync would downgrade nav 2.31.0 to 2.30.0': root cause is that bob-cli-78.6 ran a raw git commit (db8699a) in the linked bob-plugins checkout, so the SASE finalizer had nothing to push; the checkout was later re-cloned and the commit is gone from every checkout, and the 10:03Z sync left the vault (and the Mac) on nav 2.30.0 without the Task Card subtree pass. Its fragments are recoverable byte-exact from ~/.local/state/bob-cli/plugin-backups/20261013-100316/bob-navigation-hotkeys/main.js (rebuild cmp-identical; npm test 2621/2626 with only 6v/6w failing); its 13-case gestures test is lost. This is epic work, planned as a landing tale.

[2026-10-13T11:52:03Z · 7c] Verified: bob-cli a2e92bc/23dbefe/96bf514/693a71b/6eceb00 (lib cascade 199 + CLI 130 tests); bob-plugins 53ec2eb/5d6392e (220/220 cascade/pull-in/successor/promotion tests); memory records and 6y/72/75 coordination notes present; only unrelated drift (bob-cli 801759a/576a3e0 docs, bob-plugins 054ce2e stats). Re-landed bob-cli-78.6's twice-lost nav-gestures release (raw commit db8699a never pushed; the first restore was discarded uncommitted when the landing's monitor/continuation chain failed) from the saved landing patch, byte-exact cmp with backup and vault; gestures test 15 cases pass; npm test 2643/2648 (only allowed bob-cli-6v ×4 unblocked-glyph and bob-cli-6w ×1 Keep counts once); validate OK; committed 4f0cc94. Deployed: this host already on 2.31.0 (verified identical); MacBook synced to 2.31.0. Bryan to pilot Ctrl+Shift+P Depends on/Schedule on a parent ^prj. Follow-ups: bob-cli-7a (glossary), bob-cli-79 (pre-existing promotion anchors race), +1 on bob-cli-6v/6w; 6m and 3w already tracked. No symvision recipe (the bob-cli justfile defines none).

## Attachments

- 🔒 20261013\_061115.png · image/png · 2880×1664 · 236.956 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-78.1](bob-cli-78.1.md) | Sub-project cascade contract and vectors | ✓ closed | small | 2026-10-13 | 1 | 1 |
| [bob-cli-78.2](bob-cli-78.2.md) | Reconcile derives, tags, and reverses the cascade | ✓ closed | medium | 2026-10-13 | 1 | 1 |
| [bob-cli-78.3](bob-cli-78.3.md) | Close paths honour the tag proxy and pull in parents | ✓ closed | medium | 2026-10-13 | 1 | 1 |
| [bob-cli-78.4](bob-cli-78.4.md) | Capture link guard, destinations, and & refuse cascade-blocked targets | ✓ closed | medium | 2026-10-13 | 1 | 1 |
| [bob-cli-78.5](bob-cli-78.5.md) | Navigation sub-project discovery, tag proxy, and subtree planner | ✓ closed | medium | 2026-10-13 | 1 | 1 |
| [bob-cli-78.6](bob-cli-78.6.md) | Task Card Depends on and Schedule apply and reverse the cascade | ✓ closed | medium | 2026-10-13 | 0 | 0 |
| [bob-cli-78.7](bob-cli-78.7.md) | Cycler and block-id-prompt honour the cascade and pull in parents | ✓ closed | medium | 2026-10-13 | 1 | 2 |
| [bob-cli-78.8](bob-cli-78.8.md) | Install, verify on a vault copy, reach the MacBook, and record | ✓ closed | small | 2026-10-13 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-78: Sub-project cascade for project blocking and the project pull-in [closed]"]
    n1["bob-cli-78.1: Sub-project cascade contract and vectors [closed]"]
    n2["bob-cli-78.2: Reconcile derives, tags, and reverses the cascade [closed]"]
    n3["bob-cli-78.3: Close paths honour the tag proxy and pull in parents [closed]"]
    n4["bob-cli-78.4: Capture link guard, destinations, and & refuse cascade-blocked targets [closed]"]
    n5["bob-cli-78.5: Navigation sub-project discovery, tag proxy, and subtree planner [closed]"]
    n6["bob-cli-78.6: Task Card Depends on and Schedule apply and reverse the cascade [closed]"]
    n7["bob-cli-78.7: Cycler and block-id-prompt honour the cascade and pull in parents [closed]"]
    n8["bob-cli-78.8: Install, verify on a vault copy, reach the MacBook, and record [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n5
    n1 -.-> n7
    n2 -.-> n3
    n2 -.-> n4
    n2 -.-> n8
    n3 -.-> n8
    n4 -.-> n8
    n5 -.-> n6
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-78.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-78.1/README.md) | [bob-cli-78.1](bob-cli-78.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-78.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-78.2.md) | [bob-cli-78.2](bob-cli-78.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-78.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-78.3/README.md) | [bob-cli-78.3](bob-cli-78.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-78.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-78.4/README.md) | [bob-cli-78.4](bob-cli-78.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-78.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-78.5/README.md) | [bob-cli-78.5](bob-cli-78.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-78.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-78.7/README.md) | [bob-cli-78.7](bob-cli-78.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a2e92bc`](https://github.com/bobs-org/bob-cli/commit/a2e92bcb8f11c9a0d209bfa5d5afb65d13595375) | docs(tasks): cascade contract for parent/ancestors/descendants | [bob-cli-78.1](bob-cli-78.1.md) | 2026-10-13 03:25:05 EDT |
| bob-cli | [`23dbefe`](https://github.com/bobs-org/bob-cli/commit/23dbefe507eac92896f660512733b1040371a8f9) | docs(memory): record subproject blocking cascade | [bob-cli-78.7](bob-cli-78.7.md) | 2026-10-13 03:52:50 EDT |
| bob-plugins | [`bob-plugins@53ec2eb`](https://github.com/bobs-org/bob-plugins/commit/53ec2eb1c8cc12413c757c06d4a2d6b4ef5ac85d) | feat(plugins): honor inherited project blocking | [bob-cli-78.7](bob-cli-78.7.md) | 2026-10-13 03:53:52 EDT |
| bob-plugins | [`bob-plugins@5d6392e`](https://github.com/bobs-org/bob-plugins/commit/5d6392e9b9d70e22bd42f084baca4873718cf5bc) | feat(nav): cascade project blocking through sub-projects | [bob-cli-78.5](bob-cli-78.5.md) | 2026-10-13 03:58:34 EDT |
| bob-cli | [`96bf514`](https://github.com/bobs-org/bob-cli/commit/96bf514e6dc1d4535704bde59c4159ca9b50aa9d) | feat(projects): reconcile inherited sub-project blocking | [bob-cli-78.2](bob-cli-78.2.md) | 2026-10-13 04:53:27 EDT |
| bob-cli | [`693a71b`](https://github.com/bobs-org/bob-cli/commit/693a71bff36d1890aceb2dead0884ae4fc6be2b6) | feat(capture): honour cascade tag proxy in link guard and & | [bob-cli-78.4](bob-cli-78.4.md) | 2026-10-13 05:38:40 EDT |
| bob-cli | [`6eceb00`](https://github.com/bobs-org/bob-cli/commit/6eceb00b76e1b4b93647451b3febdae07723d8dc) | feat(task-complete): honor project close cascade with tag proxy and pull-in | [bob-cli-78.3](bob-cli-78.3.md) | 2026-10-13 05:54:32 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-78.1][1] | epic context | 1 |
| read-by | [agent:bob-cli-78.3][2] | Need epic scope and decisions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-78.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-78.3/README.md

<!-- sase:referenced-by:end -->
