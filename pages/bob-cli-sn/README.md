# Bead: bob-cli-sn — First-req scoop and tidy file direct link-only Gmail wire bullets into Notes, silently unwiring thread watch

[Bead Pages](../README.md) / bob-cli-sn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.71.final` · **Size:** medium
**Created:** 2026-12-01 10:59:11 EST · **Closed:** 2026-12-01 13:07:13 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-rt][1] | Same Authored-misclassification-feeds-the-loose-note-scoop mechanism; rt fixes REOPEN LOG, sn fixes link-only Gmail wire bullets — coordinate the classifier/scoop fix |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rt/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/task_block_layout.rs:176,566 (is_loose_note / scoop) + src/native/task_children.rs (Authored) vs src/native/gmail/sync/scan.rs direct-child watch rule`

**Repro (code-verified on master, workspace bob-cli_10):**

1. `src/native/gmail/sync/scan.rs` (watch-target scan, ~line 462-469): a Gmail Task watches a thread when the mail-note wikilink sits on the task line (`LinkPlacement::TaskLine`) **or** on a direct link-only child bullet (`direct_children(...)` + `link_only_bullet(...)` -> `LinkPlacement::ChildBullet`). Only *direct* children are scanned; a link nested inside a drawer does not watch.
2. `src/native/task_children.rs`: a direct `- [[mail/...]]` link-only bullet matches no managed-line/drawer/req rule, so it classifies as `TaskChildKind::Authored`.
3. `src/native/task_block_layout.rs:176-177`: `is_loose_note()` is `matches!(self.kind, TaskChildKind::Authored)` — no link-only or mail exclusion.
4. `src/native/task_block_layout.rs:566`: the loose-note rule fires for every `Authored` child in `Zone::Authored` on a req-owning task, so the first-req scoop / `bob task tidy` files the wire bullet into `- **Notes**`.
5. After the move the bullet is a grandchild under the drawer, so step 1 no longer matches: the task silently stops watching its Gmail thread (no reply/bounce hold lift, no nudge resurfacing).

To reproduce live: give a Gmail Task that wires through a direct link-only child bullet its first requirement (or run `bob task tidy` on such a req-owning task), then rerun the Gmail watch scan and observe the task is no longer a watch target.


**Impact:** Any req-owning Gmail Task wired through a child bullet loses its `#awaiting_reply` watch semantics (decisions:gmail-reply-wait-is-a-tagged-hold) after one tidy/scoop, with no error and no visible change beyond the bullet moving into Notes. Same mechanism family as bob-cli-rt (REOPEN LOG scooped into Notes): both are `Authored` misclassifications feeding the loose-note scoop; a shared fix should decide whether link-only wire bullets become a distinct child kind or an explicit scoop exclusion.

Found by the 2026-12-01 task-anatomy research swarm (gem report) and independently code-verified by the consolidating lead researcher; filed from research, not from implementation work.

## Notes

[2026-12-01T18:07:13Z · bob-cli-sq.2] sq.1 adds TaskChildKind::Wire for direct link-only mail bullets (pinned slot, scoop/tidy/merge never move it); sq.2 carries the wire rule into every req-lines/layout twin (taskReqIsGmailWireBullet, pinned desired-order, violations skip, loose-note exclusion). Verified: RL64/RL65/RW69/RQ23 pass on cycler+nav twins, build:check + twin-copies green, bob plugins sync deployed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sn: First-req scoop and tidy file direct link-only Gmail wire bullets into Notes, silently unwiring thread watch [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sq.2][1] | Need sn scope to verify twin phase covers it | 1 |
| read-by | [agent:research.71.final][2] | Check whether the related link and ready status landed after the timed-out command | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sq.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.71.final/README.md

<!-- sase:referenced-by:end -->
