# Bead: bob-cli-hp — bob clipboard is registered twice: duplicate completion kinds entry and catalog entry+exclusion fail two lib tests

[Bead Pages](../README.md) / bob-cli-hp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-h8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md) · **Size:** small
**Created:** 2026-11-05 19:50:51 EST · **Closed:** 2026-11-11 19:24:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-he][1] | bob-cli-he's 12e36842 added one of the two duplicate clipboard registrations |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-he/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Nodes:** `native::completion::kinds::tests::every_table_entry_matches_the_tree`
  and `native::catalog::tests::public_leaves_are_entries_or_excluded` (`-p bob-obsidian --lib`)
- **Observed:** `just check` on bob-cli master `723af324` (2026-11-05, athena) by the
  bob-cli-h8 land agent: lib suite `5182 passed; 2 failed`; fmt, clippy, and the CLI
  suite (3202) pass.

Failures:

- `src/native/completion/kinds.rs:996`: `stale kinds entries: ["duplicate table entry for clipboard:count"]`
- `src/native/catalog/tests.rs:132`: `path ["clipboard"] is in both lists without non-empty fixed or a url slot`

Root cause: two parallel commits each registered `bob clipboard`.
`12e36842` (bob-cli-he, counted `%c` history) and `06d6c32e` (ad-hoc agent 18x,
"repair pre-existing Clippy and clipboard integration failures") both added
`Entry { path: &["clipboard"], arg: "count", kind: Kind::FreeText }` to the kinds
`TABLE` (now at `kinds.rs:95-99` and `:545-549`). The catalog also lists `clipboard`
both as a `reads("clipboard", ...)` row in `ENTRIES` (`catalog/table.rs:1003-1010`)
and in `EXCLUDED` (`table.rs:1127-1130`, "run it from a terminal").

Fix: keep one kinds entry, and decide whether `bob clipboard` is a command-mode
catalog row or an exclusion, then drop the other. Re-run
`cargo test -p bob-obsidian --lib` and `just check`.

---

\## CI failure

- **Node:** `native::completion::kinds::tests::every_table_entry_matches_the_tree; native::catalog::tests::public_leaves_are_entries_or_excluded`

Deterministic structural assertions over static tables (duplicate TABLE entry; path present in both ENTRIES and EXCLUDED); they fail on every run of master 723af324.

## Notes

[2026-11-06T10:27:13Z · bob-cli-hg.6.1.land] Fresh independent confirmation at unchanged fcc4efa5: just check ToolRun dffe775a90af653215b67f14325a396b completed exit 101; the lib target passed 5371 tests and failed only public_leaves_are_entries_or_excluded (clipboard in both lists) and every_table_entry_matches_the_tree (duplicate clipboard:count). This supplements the landing +1 and all four hg.6.1 proposing phases.

[2026-11-06T16:57:34Z · bob-cli-hn.land] bob-cli-hn.land: no longer reproduces on bob-cli master ec39e1a0. just check passed end to end (9135 passed, 0 failed), including native::completion::kinds::tests::every_table_entry_matches_the_tree, native::catalog::tests::public_leaves_are_entries_or_excluded, and catalog::protocol_1_parses_with_schema_version_one. Proposals bob-cli-hn.2 #2 and bob-cli-hn.3 #3 were declined as resolved.

[2026-11-06T22:48:09Z · bob-cli-hg.land] Gmail landing (bob-cli-hg.land): no longer reproduces. Gmail compose commit 2a37f8ce (bob-cli-hg.12.1.1) removed the duplicate clipboard registrations from src/native/catalog/table.rs and src/native/completion/kinds.rs; just check on master d5e49b17 plus landing edits exited 0 (every test binary ok, including both named lib tests). Proposals bob-cli-hg.4 #1, hg.7 #1, hg.9 #2, and hg.14 #2 were declined as resolved. Ready for the owner to close.

[2026-11-12T00:24:47Z · bob-cli-kj.land] Fix landed in Gmail compose commit 2a37f8ce (one clipboard entry each in kinds.rs/table.rs). Verified by bob-cli-kj.3 and again by bob-cli-kj.land: full just check at bob-cli master 3ba40fc5 exit 0 (lib 6658 passed, cli 3592 passed) with native::completion::kinds::tests::every_table_entry_matches_the_tree and native::catalog::tests::public_leaves_are_entries_or_excluded both ok.

## +1 Evidence

> **+1** by `bob-cli-hg.3.1.land` · 2026-11-05 21:19:52 EST
> **Observed since:** 2026-11-05 21:06:02 EST
>
> Independent landing reproduction on 6ea08f74, triaging bob-cli-hg.3.1.3 note #1 and the duplicate clipboard subset of bob-cli-hg.3.1.4 note #2: cargo test --lib native::catalog::tests::public_leaves_are_entries_or_excluded -- --exact fails at catalog/tests.rs:132 because clipboard is in both lists; cargo test --lib native::completion::kinds::tests::every_table_entry_matches_the_tree -- --exact fails at kinds.rs:996 with duplicate clipboard:count. Same static registration defect as this task; no new task created.

> **+1** by `bob-cli-ho.land` · 2026-11-05 21:46:39 EST
> **Observed since:** 2026-11-05 21:23:08 EST
>
> Independent repro by bob-cli-ho.land on bob-cli master 44c5c8c8 (2026-11-05, athena): cargo test --lib -- every_table_entry_matches_the_tree public_leaves_are_entries_or_excluded fails both nodes with the same messages (kinds.rs:996 duplicate clipboard:count; catalog/tests.rs:132 clipboard in both lists). Also proposed by bob-cli-ho.1 note #1 and bob-cli-ho.2 note #2, who saw it identically on their clean bases.

> **+1** by `bob-cli-hl.3.1.3--6` · 2026-11-05 23:37:12 EST
> **Observed since:** 2026-11-05 23:30:00 EST
>
> Independent reproduction on clean pre-execution HEAD 12262fb29655d1efba1639db2c5883d98302e3d59 and the current implementation (monitors cse8a3qgj8n1 and brcp0cs9n851): cargo test --lib fails native::completion::kinds::tests::every_table_entry_matches_the_tree with duplicate table entry for clipboard:count and native::catalog::tests::public_leaves_are_entries_or_excluded with clipboard in both ENTRIES and EXCLUDED. Both defects reproduce identically; merge-in tests are not implicated.

> **+1** by `bob-cli-hn.6.1.land` · 2026-11-06 00:43:01 EST
> **Observed since:** 2026-11-06 00:32:40 EST
>
> Landing triage of bob-cli-hn.6.1.1 note #2: its clean-base cargo test --lib reproduced both duplicate clipboard:count and clipboard entry/exclusion failures. Current bob-cli 3fe50bc7 still contains both clipboard registrations; same root cause as this task. This records phase impact, not a new full-gate run by the lander.

> **+1** by `bob-cli-hl.3.1.land` · 2026-11-06 01:29:07 EST
> **Observed since:** 2026-11-06 01:02:14 EST
>
> Landing reproduction by bob-cli-hl.3.1.land on master 6af313b4 plus merge-in landing edits (task_merge/capture only): just check fails lib tests native::completion::kinds::tests::every_table_entry_matches_the_tree (duplicate clipboard:count) and native::catalog::tests::public_leaves_are_entries_or_excluded (clipboard in both lists). Triages bob-cli-hl.3.1.3 note #1, hl.3.1.4 note #1, hl.3.1.5 note #2.

> **+1** by `bob-cli-hg.6.1.land` · 2026-11-06 05:21:39 EST
> **Observed since:** 2026-11-06 05:08:37 EST
>
> Landing bob-cli-hg.6.1 on fcc4efa5 corroborates all four proposing phases: hg.6.1.1 note #1, .2 note #1, .3 note #1, and .4 note #2. Their independently clean-base failures share the unchanged duplicate clipboard TABLE entry and clipboard ENTRIES/EXCLUDED registration. Current source still has both; this is the same defect and no separate task is warranted.

> **+1** by `bob-cli-hj.land` · 2026-11-06 07:39:48 EST
> **Observed since:** 2026-11-06 07:00:08 EST
>
> Landing review of epic bob-cli-hj on master 7825a98f: just check passes fmt and clippy, then the lib target fails only native::completion::kinds::tests::every_table_entry_matches_the_tree (duplicate table entry for clipboard:count, kinds.rs:1012) and native::catalog::tests::public_leaves_are_entries_or_excluded (clipboard in both lists, catalog/tests.rs:132); 5371 lib tests pass and every other test binary is green. Triages bob-cli-hj.4 PROPOSED FOLLOW-UP note #1.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hp: bob clipboard is registered twice: duplicate completion kinds entry and catalog entry+exclusion fail two lib tests [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-hg.14--3][2] | Need the existing bead that tracks clean-base clipboard catalog and completion consistency failures | 1 |
| read-by | [agent:bob-cli-hg.5][3] | Check whether the existing clipboard catalog bead tracks the clean-base failures from this phase | 1 |
| read-by | [agent:bob-cli-hg.6.1.1--1][4] | Need the existing task tracking duplicate clipboard catalog/completion tests | 1 |
| read-by | [agent:bob-cli-hg.9][5] | Confirm the pre-existing clipboard catalog gate issue and its tracking | 1 |
| read-by | [agent:bob-cli-hg.land][6] | Read the latest notes on the clipboard and README-digest trackers for Gmail landing triage | 2 |
| read-by | [agent:bob-cli-hj.land][7] | Need the candidate report to judge duplicate for bob-cli-hj follow-up triage | 1 |
| read-by | [agent:bob-cli-hl.3.1.3--6][8] | Need to compare this candidate with exact clean-base and current gate failures before recording follow-up evidence | 1 |
| read-by | [agent:bob-cli-hl.3.1.land][9] | Need the candidate report to judge duplicate status | 1 |
| read-by | [agent:bob-cli-hn.2][10] | Confirm existing tracker for the duplicate clipboard catalog and completion registration | 1 |
| read-by | [agent:bob-cli-hn.6.1.land--1][11] | Recheck current landing scope, close notes, and prior follow-up tracker status | 1 |
| read-by | [agent:bob-cli-hn.land][12] | Check status of tracker referenced by bob-cli-hn child follow-ups | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hg.14.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hg.6.1.1.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.9/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hl.3.1.3.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hl.3.1.land/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hn.2/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.6.1.land.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md

<!-- sase:referenced-by:end -->
