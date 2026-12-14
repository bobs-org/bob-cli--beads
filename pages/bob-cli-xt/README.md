# Bead: bob-cli-xt — Prose Snapshots: keep the text first, then print a reading copy

[Bead Pages](../README.md) / bob-cli-xt

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.land`
**Created:** 2026-12-13 20:24:13 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/prose_snapshots.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md

<!-- sase:links:end -->

## Description

One gesture on a prose note keeps its exact text as a version that can never change, then prints a Highlights PDF from that text and files a reading task. Keeping only the text is an equally visible second choice. Every version, including the three Bryan already made by hand, is listed, readable and comparable from a Snapshots cabinet on the Prose Card, and bob never writes a byte into the note.

## Notes

[2026-12-14T13:44:23Z · ir--code] DISCOVERED ISSUE: bob-plugins `npm test` fails on master d61306de (reproduced on an untouched worktree, then walked over the last 45 commits; every file below passes at 7f879b37). Three tests fail from a8e1ae05 (xt.7, typed Prose property editor): test-ledger-tools-ref-reparent.cjs 'one lifecycle catalog probe confirms reparent beside both contracts' and 'a pre-reparent binary re-probes only to the bound...' now get 'probing' where they expect 'confirmed', and test-navigation-notebook-gestures.cjs 'parentRuleKindOf mirrors bob's note classification' gets 'prose' where it expects 'other'. One fails from 00fe1dd7 (Changes since / Changes in): test-plugin-bundle-budgets.cjs reports bob-articles 134465 bytes over its 118172 ceiling and bob-project-tasks 9760 over 9074. test-prose-field-roles.cjs also fails at d61306de on bob-ledger-tools/src/241ts-plugin-snapshot-sheet.js:149, a text control with no bob-text role. Impact: the test gate is red for every bob-plugins change. Found while implementing plan:202612/successor_cancel_reason_layout.md; not caused by it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-xt.1](bob-cli-xt.1.md) | Print prose notes as prose, footnotes included | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.10](bob-cli-xt.10.md) | What changed, inside the version sheet | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.11](bob-cli-xt.11.md) | Accept it on the real post, then settle memory | ✓ closed | medium | 2026-12-13 | 1 | 3 |
| [bob-cli-xt.2](bob-cli-xt.2.md) | The write-once store, one history, and the card's data | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.3](bob-cli-xt.3.md) | Typed settings for prose notes | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.4](bob-cli-xt.4.md) | \`bob prose snapshot\`, keeping the text | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.5](bob-cli-xt.5.md) | Reading copies printed from the kept text | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.6](bob-cli-xt.6.md) | Compare versions, and recover old ones from git | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.7](bob-cli-xt.7.md) | The \`=\` editor on prose notes | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.8](bob-cli-xt.8.md) | The Snapshots cabinet and the version sheet | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.9](bob-cli-xt.9.md) | The Snapshot sheet and every door to it | ✓ closed | medium | 2026-12-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xt: Prose Snapshots: keep the text first, then print a reading copy [in_progress]"]
    n1["bob-cli-xt.1: Print prose notes as prose, footnotes included [closed]"]
    n2["bob-cli-xt.10: What changed, inside the version sheet [closed]"]
    n3["bob-cli-xt.11: Accept it on the real post, then settle memory [closed]"]
    n4["bob-cli-xt.2: The write-once store, one history, and the card's data [closed]"]
    n5["bob-cli-xt.3: Typed settings for prose notes [closed]"]
    n6["bob-cli-xt.4: `bob prose snapshot`, keeping the text [closed]"]
    n7["bob-cli-xt.5: Reading copies printed from the kept text [closed]"]
    n8["bob-cli-xt.6: Compare versions, and recover old ones from git [closed]"]
    n9["bob-cli-xt.7: The `=` editor on prose notes [closed]"]
    n10["bob-cli-xt.8: The Snapshots cabinet and the version sheet [closed]"]
    n11["bob-cli-xt.9: The Snapshot sheet and every door to it [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n1 -.-> n3
    n2 -.-> n3
    n4 -.-> n6
    n4 -.-> n10
    n5 -.-> n9
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n11
    n8 -.-> n2
    n9 -.-> n11
    n10 -.-> n2
    n10 -.-> n11
    n11 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.1.md) | [bob-cli-xt.1](bob-cli-xt.1.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.10/README.md) | [bob-cli-xt.10](bob-cli-xt.10.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.11.md) | [bob-cli-xt.11](bob-cli-xt.11.md) | 3 |
| [bbugyi200.athena.bob-cli-xt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.2/README.md) | [bob-cli-xt.2](bob-cli-xt.2.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.3/README.md) | [bob-cli-xt.3](bob-cli-xt.3.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.4/README.md) | [bob-cli-xt.4](bob-cli-xt.4.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.5/README.md) | [bob-cli-xt.5](bob-cli-xt.5.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.6/README.md) | [bob-cli-xt.6](bob-cli-xt.6.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.7/README.md) | [bob-cli-xt.7](bob-cli-xt.7.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.8.md) | [bob-cli-xt.8](bob-cli-xt.8.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.9/README.md) | [bob-cli-xt.9](bob-cli-xt.9.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.land/README.md) | [bob-cli-xt](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5d6469e`](https://github.com/bobs-org/bob-cli/commit/5d6469ee6d14275fe2018d8ab0710c0a8c9a211f) | feat(props): add prose settings contract with prose-aware parents | [bob-cli-xt.3](bob-cli-xt.3.md) | 2026-12-13 21:46:44 EST |
| bob-cli | [`8c4c8e0`](https://github.com/bobs-org/bob-cli/commit/8c4c8e0b41b652d90aa5927c6800006b052f4c53) | feat(highlights): print prose notes with PROSE masthead and real footnotes | [bob-cli-xt.1](bob-cli-xt.1.md) | 2026-12-13 22:30:05 EST |
| bob-plugins | [`bob-plugins@a8e1ae0`](https://github.com/bobs-org/bob-plugins/commit/a8e1ae05fba7c393a2385924e3c74a2ef39918c3) | feat(prose): add typed Prose property editor | [bob-cli-xt.7](bob-cli-xt.7.md) | 2026-12-13 22:33:14 EST |
| bob-cli | [`6f7fe21`](https://github.com/bobs-org/bob-cli/commit/6f7fe21300bf45802b5ec3439f012670b4084497) | feat(prose): add verified snapshot history | [bob-cli-xt.2](bob-cli-xt.2.md) | 2026-12-13 23:04:06 EST |
| bob-plugins | [`bob-plugins@27b268c`](https://github.com/bobs-org/bob-plugins/commit/27b268c5a4c845d3b11e97b06171879a3725561e) | feat(snapshots): add Prose snapshots cabinet | [bob-cli-xt.8](bob-cli-xt.8.md) | 2026-12-13 23:45:38 EST |
| bob-cli | [`2d8f27e`](https://github.com/bobs-org/bob-cli/commit/2d8f27eb1241b0492172412ba844b635a8921f6b) | feat(prose): keep a prose note's text with \`bob prose snapshot\` | [bob-cli-xt.4](bob-cli-xt.4.md) | 2026-12-14 01:57:05 EST |
| bob-cli | [`2fc8f18`](https://github.com/bobs-org/bob-cli/commit/2fc8f182c32d68ad01eaa45f70df2a59f891eec8) | feat(prose): compare versions and recover unread copies from git | [bob-cli-xt.6](bob-cli-xt.6.md) | 2026-12-14 02:47:04 EST |
| bob-cli | [`f3f35b3`](https://github.com/bobs-org/bob-cli/commit/f3f35b3ebe7fadf3484a7a3473f0e5fe2ae9f5a8) | feat(prose): print reading copies from kept snapshots | [bob-cli-xt.5](bob-cli-xt.5.md) | 2026-12-14 04:29:27 EST |
| bob-plugins | [`bob-plugins@00fe1dd`](https://github.com/bobs-org/bob-plugins/commit/00fe1dd7f48ee2df6c309ed2f096600de59edf57) | feat(snapshots): add Changes since and Changes in to the version sheet | [bob-cli-xt.10](bob-cli-xt.10.md) | 2026-12-14 06:36:08 EST |
| bob-plugins | [`bob-plugins@d61306d`](https://github.com/bobs-org/bob-plugins/commit/d61306de7716f61788863816bdfecc5ed4991b0c) | feat(snapshots): add Snapshot sheet with five entry doors and prose reroute | [bob-cli-xt.9](bob-cli-xt.9.md) | 2026-12-14 06:50:38 EST |
| bob-cli | [`2b25178`](https://github.com/bobs-org/bob-cli/commit/2b25178d641f14505ac3ea4076e31665032b63cd) | fix(prose): settle prose snapshots and record them in memory | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:21:02 EST |
| bob-plugins | [`bob-plugins@4281005`](https://github.com/bobs-org/bob-plugins/commit/428100515076fa7cd1388f918fac3c5edd0bf711) | fix(snapshots): make the Snapshot sheet work end to end | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:23:04 EST |
| bob-cli | [`725e292`](https://github.com/bobs-org/bob-cli/commit/725e2926c9fd7dd53f0c87547e9bbd4a4b9e162c) | fix(prose): archive before \`bob ref create\` prints in a symlinked vault | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 11:09:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mm--code][1] | Check whether the active epic caused the bob-plugins unit failures I found | 1 |
| read-by | [agent:bob-cli-xs.land][2] | Sibling epic that landed work in parallel; need its state and notes | 1 |
| read-by | [agent:bob-cli-xt.10][3] | Need parent epic scope and which phases already landed | 1 |
| read-by | [agent:bob-cli-xt.4][4] | Need epic-level context, notes, and sibling phase status | 1 |
| read-by | [agent:ir--code][5] | Check whether the snapshot epic already records the bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.10/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
