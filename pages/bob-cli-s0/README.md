# Bead: bob-cli-s0 — Make backslash the item-start alias for hash

[Bead Pages](../README.md) / bob-cli-s0

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gd` · **Assignee:** `bob-cli-s0.land`
**Created:** 2026-11-29 11:33:09 EST · **Closed:** 2026-11-29 22:47:51 EST
**Plan:** [202611/backslash\_hash\_item\_start\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/backslash_hash_item_start_alias.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/backslash_hash_item_start_alias.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/backslash_hash_item_start_alias.md

<!-- sase:links:end -->

## Description

Typing `\` at the start of an empty capture item types `#` and opens the task-type menu, so type leads apply with one unshifted key; bob decides the alias and Bob Mac Capture drops its blank-draft `\` -> `/` Go To gesture.

## Notes

[2026-11-29T20:10:47Z · bob-cli-s0.land] LANDING AUDIT (2026-11-29): Reviewed s0 (no earlier notes, no parent), both children and every note, approved plan:202611/backslash_hash_item_start_alias.md, and governing decisions. Read actual Rust/Swift source and epic commits bob-cli 0b5ea0fd + 5858e607 and Mac f3f21d67. The selected item_start branch and authorized Capture Alias-only memory changes landed. Rust guards, alias stamp, reverse tip, literal vectors, and idempotence match the plan; Mac dropped app-local Go To, added the lesson/fixtures, and preserves native hash double-tap and ordinary slash Go To. Independently verified macOS run 46301091018 succeeded through lint/build/test/bundle/smoke/install; snapshot b47e08abceb7660b736729ea3db449f11a85c844 and landed f3f21d67 share tree 1878ac9e76aaea74dd572d0b640961c6a9795f4d. Phase s0.1 note #1 commit exists; s0.2 note #2 macOS evidence is valid.

INTEGRATION: Inspected all commits since epic creation 2026-11-29T16:33:09Z, including f83c6691 requirements, b35b52f2 Gmail, ba21ee13/ba3abf84 prose, cabinet/prose glossary and Highlights docs. Fetched base master; bob-cli e3933f25 has no unseen upstream commits, Mac f3f21d67 has no post-epic changes. No integration edits are needed for these unrelated changes. Concurrent s3 percent directives have not landed here; the repair coder must recheck shared completion code for later drift.

FOLLOW-UP TRIAGE COMPLETE using /sase_new_task: The sole proposal is s0.2 note #1, the json-outputs 6012/6000 budget already tracked by s2. Searched CI-task duplicates, swept recent CI tasks, inspected active epics and s1.1/s1.2. Exact count_words/check_budget reproduction: pre-epic 976fa79f=6000; b35b52f2 (Gmail), ba21ee13 and 0b5ea0fd=6012/failing; ba3abf84 and current e3933f25=5994/no budget finding. Recorded this independent historical evidence and current resolution on s2. Declined a new task or new +1/promotion because this specific historical failure is already resolved, not remaining s0 work. No other proposals were present. Carry this outcome into the eventual close note.

LANDING BLOCKERS CAUSED BY THIS EPIC: (1) Original plan Behavior contract/Mac Capture requires Space or Escape on the empty alias-opened type menu to restore the key. f3f21d67 does not implement it: applyNativeRewrite arms only hashAliasLiteralArm for backslash/#; the Space/Escape restore path uses equalsGestureArm, populated only for modifier aliases =/./;. The router handles a matching second backslash only; Space falls through leaving #<space>, and controller .escape only dismisses completion leaving #. Add a Bob-proved native restore with stale/IME/modal/selection protection and behavioral regression coverage, preserving existing double-tap semantics. (2) Mac docs/typing-tips.md Version skew rows are reversed: new Bob/old Mac is described as old Bob/new Mac and vice versa. (3) The approved plan required a breaking Mac commit for retiring the shortcut, but f3f21d67 omitted !; carry the breaking marker and migration description in the repair commit without rewriting history. These remain epic work, not task follow-ups.

CLOSEOUT: epic-symbols s0 currently reports none. Epic stays in_progress and its plan stays unfinished. Authoring a medium tale for these repairs with s0 close, just symvision, and original plan status: done as its final work; no separate lander resumption and no dependency on the tale own final SHA/push/CI. No source edits or just check run in this audit/planning turn.

[2026-11-30T03:47:51Z · bob-cli-s0.land--8] Completed and verified bob-cli-s0. The epic is parentless; reviewer decisions are scope=item_start and memory_capture_alias=yes (authorized glossary:capture-alias only). Both descendants bob-cli-s0.1 and bob-cli-s0.2 are closed with done resolution and their completion notes reviewed.

The Mac phase removes the blank-draft backslash-to-Go-To gesture while `/` still opens Go To and Command-\\ remains the Capture/Pomodoro shortcut. Bob's `hash_item_start` result arms restoration only for the exact unchanged draft, caret, and empty task-type completion. Space, Escape, and Ctrl+[ restore the key through one native NSTextView replacement; the hosted regression test confirms each restoration is undone with one native undo. Menu navigation, Unicode preceding items, query/caret changes, native edit refusal, delayed stale Bob replies, type-lead acceptance, marked-text/IME, modal dispatch, and `q` as query text are covered. The Mac stays a Bob JSON client and does not reimplement capture grammar.

Current Mac HEAD d2dbeee7 has tree 1fd81b72e4ab89f7e08d306ab59863f6d3f02ac6. Exact-SHA macOS CI run 46345679052 passed lint, build, tests, bundle/signature, launch smoke, and install/reinstall; snapshot SHA 8ae728153e1101c0939fe2ca6b7ba09a1ac087f5 has the same tree. Current gates: bob-cli just check 0; bob-cli docs-check 0 (449 passed, one skipped); Mac docs-check 0; Mac CI 0; Mac tree equality 0; symvision 0; epic-symbol audit reports no s0 symbols. Athena portable-check returned 1 only for broad Swift formatter warnings from its Swift 6.0.0 formatter; CI formatting is green. No unrelated files were mass-formatted.

Current bob-cli HEAD 4904aca6 includes upstream capture-directive changes since the first audit; the app continues to consume Bob's generic spans and the current CLI and Mac gates pass. The s0.2 JSON-output budget proposal (6012/6000) is tracked by bob-cli-s2; its note records the historical overage and its later resolution to 5994 words, and current docs-check passes. The unrelated diagram flake remains recorded by ready task bob-cli-s6; no duplicate was created.

The required breaking Mac gesture-removal commit is present as `feat(mac-capture)!: complete item-start backslash restoration` (d2dbeee7). The approved plans file is now status: done.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-s0.1](bob-cli-s0.1.md) | bob-cli item-start backslash-to-hash alias and tip | ✓ closed | small | 2026-11-29 | 1 | 1 |
| [bob-cli-s0.2](bob-cli-s0.2.md) | Retire the blank-draft Go To alias and adopt hash\_item\_start | ✓ closed | medium | 2026-11-29 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s0: Make backslash the item-start alias for hash [closed]"]
    n1["bob-cli-s0.1: bob-cli item-start backslash-to-hash alias and tip [closed]"]
    n2["bob-cli-s0.2: Retire the blank-draft Go To alias and adopt hash_item_start [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.1.md) | [bob-cli-s0.1](bob-cli-s0.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-s0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.2.md) | [bob-cli-s0.2](bob-cli-s0.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-s0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.land.md) | [bob-cli-s0](README.md) | 9 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0b5ea0f`](https://github.com/bobs-org/bob-cli/commit/0b5ea0fd569620aab3cb6f300092a311732d76bf) | feat(capture): type # from an item-start backslash | [bob-cli-s0.1](bob-cli-s0.1.md) | 2026-11-29 12:47:43 EST |
| bob-cli | [`5858e60`](https://github.com/bobs-org/bob-cli/commit/5858e607e01f86d0fcec86b714ab87558149f04b) | docs(capture): describe item-start backslash hash alias | [bob-cli-s0.2](bob-cli-s0.2.md) | 2026-11-29 14:13:10 EST |
| bob-mac-capture | [`bob-mac-capture@f3f21d6`](https://github.com/bobs-org/bob-mac-capture/commit/f3f21d67aa6bdb40db03ba1cfd7eb929a5e509b2) | feat(capture): retire blank-draft Go To backslash arm | [bob-cli-s0.2](bob-cli-s0.2.md) | 2026-11-29 14:13:36 EST |
| bob-mac-capture | [`bob-mac-capture@cce38f8`](https://github.com/bobs-org/bob-mac-capture/commit/cce38f8f06f86a2bb72fe11ea4ff86391ee67a54) | feat(mac-capture)!: restore item-start backslash menu keys | [bob-cli-s0](README.md) | 2026-11-29 15:54:20 EST |
| bob-mac-capture | [`bob-mac-capture@c6615b2`](https://github.com/bobs-org/bob-mac-capture/commit/c6615b26535fef539ab7202742695d1db3ab318b) | feat(mac-capture)!: complete item-start backslash restoration | [bob-cli-s0](README.md) | 2026-11-29 16:27:30 EST |
| bob-mac-capture | [`bob-mac-capture@bca8f69`](https://github.com/bobs-org/bob-mac-capture/commit/bca8f694b52c7afaadd6ad8bfa93fe985eeff044) | feat(mac-capture)!: complete item-start backslash restoration | [bob-cli-s0](README.md) | 2026-11-29 17:29:33 EST |
| bob-mac-capture | [`bob-mac-capture@3c172bc`](https://github.com/bobs-org/bob-mac-capture/commit/3c172bc69afeaf313cdf4cf8723702e9a2f04109) | feat(mac-capture)!: complete item-start backslash restoration | [bob-cli-s0](README.md) | 2026-11-29 18:01:35 EST |
| bob-mac-capture | [`bob-mac-capture@6230481`](https://github.com/bobs-org/bob-mac-capture/commit/6230481357381acbaeb210aa5d1b67fd4566c9bf) | feat(mac-capture)!: complete item-start backslash restoration | [bob-cli-s0](README.md) | 2026-11-29 18:45:02 EST |
| bob-mac-capture | [`bob-mac-capture@d6cf6b3`](https://github.com/bobs-org/bob-mac-capture/commit/d6cf6b32d8fc9c68254c625d17b36c538d6ce3ca) | feat(mac-capture)!: complete item-start backslash restoration | [bob-cli-s0](README.md) | 2026-11-29 19:35:03 EST |
| bob-mac-capture | [`bob-mac-capture@e84b22b`](https://github.com/bobs-org/bob-mac-capture/commit/e84b22b5d3a73ade147876083feee8086169792a) | feat(mac-capture)!: complete item-start backslash restoration | [bob-cli-s0](README.md) | 2026-11-29 20:57:15 EST |
| bob-mac-capture | [`bob-mac-capture@d2dbeee`](https://github.com/bobs-org/bob-mac-capture/commit/d2dbeee7ea0921a51c9c9a84735040a7d442694e) | feat(mac-capture)!: complete item-start backslash restoration | [bob-cli-s0](README.md) | 2026-11-29 21:53:35 EST |
| bob-cli--plans | [`bob-cli--plans@ba4d112`](https://github.com/bobs-org/bob-cli--plans/commit/ba4d11261e6483ed108c1c375eddf16f358ea77f) | docs(plans): mark backslash item-start plan done | [bob-cli-s0](README.md) | 2026-11-29 22:49:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s0.land--1][1] | Re-read the epic, descendants, and notes before final landing closeout | 1 |
| read-by | [agent:bob-cli-s0.land--2][1] | Re-read the epic record before closing it with gate and phase evidence | 1 |
| read-by | [agent:bob-cli-s0.land--3][1] | Re-read the epic and its notes before closeout | 1 |
| read-by | [agent:bob-cli-s0.land--4][1] | Verify epic status, parentage, phases, decisions, and notes before normal closure | 1 |
| read-by | [agent:bob-cli-s0.land--5][1] | Audit parent, descendants, decisions, and all recorded notes before epic close | 2 |
| read-by | [agent:bob-cli-s0.land--6][1] | Re-read the epic, all direct descendants, and bob-cli-s2 with their notes before closure | 1 |
| read-by | [agent:bob-cli-s0.land--7][1] | Verify parent, status, and complete close evidence for the item-start restoration epic | 1 |
| read-by | [agent:bob-cli-s0.land--8][1] | Confirm epic parentage and final reviewer decisions before closure | 3 |
| read-by | [agent:research.68.gem][2] | Read original epic bead bob-cli-s0 that introduced item-start backslash -> hash | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s0.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.gem/README.md

<!-- sase:referenced-by:end -->
