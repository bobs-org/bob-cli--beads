# Bead: bob-cli-z0 — Universal note snapshots: one archive-first engine for every note Bob prints

[Bead Pages](../README.md) / bob-cli-z0

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.land`
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-16 10:09:58 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/universal_note_snapshots.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 16 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md

<!-- sase:links:end -->

## Description

`gs` (or `bob snapshots keep`) on any eligible note (prose, album, track, record, project, area, notebook, or ordinary note) keeps the exact bytes of everything its print reads before printing a reading copy from those bytes. Every eligible card shows that history in one Snapshots cabinet, and an album keeps one history for its album, track, and record prints.

## Notes

[2026-12-15T23:35:22Z · bob-cli-yz.3] DISCOVERED ISSUE: flaky lib test native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time (added by bob-cli-z0.3 in 5b33adc46). On bob-cli master after rebasing bob-cli-yz.3 onto 6b7906e93 (capture task-tag changes only; no highlights_ref/ref edits), RUST_TEST_THREADS=16 cargo test --lib failed it in 2 of 3 full-lib runs; it passed 5 of 5 isolated runs (cargo test --lib -- native::highlights_ref::queued_names). Panic at src/native/highlights_ref/queued_names.rs:134:14: 'free again once the first print installs: CommandError { message: "another print of post_261213 is still running on this host; try again when it finishes", code: Some("name_busy") }' — i.e. the re-lock after drop(held) still sees the stem busy. Unverified hypothesis: lock_waiting resolves its directory from the process-wide XDG_STATE_HOME on every call (queued_names.rs:66, bob_cli_state_dir()), so a concurrent test sharing or swapping that env/state dir can hold or observe the same stem's lock under parallel load. Impact: intermittently fails the canonical just check gate.

[2026-12-15T23:48:58Z · bob-cli-z0.11] DISCOVERED ISSUE (independent corroboration from the bob-cli-z0.11 conflict-repair gate): native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time failed once more in just check (RUST_TEST_THREADS=16, lib target) on the rebase of bob-cli-z0.11 onto 4e446ee20, with the same panic at queued_names.rs:134 ('free again once the first print installs', code name_busy). On the unchanged tree it passed alone and in a full-lib rerun (10005 passed), and it passed again in a later full just check. Evidence against the env-race hypothesis in note #1: TestEnvGuard is a thread-local override, and state_home() resolves XDG_STATE_HOME through env::var_os, which consults that override first (src/native/env.rs:67 and 265). The test's lock dir is therefore private to its thread under a pid-keyed scratch dir. Alternative unverified hypothesis: the Duration::ZERO re-lock right after drop(held) races with a concurrent lib test spawning a subprocess. A fork/posix_spawn child briefly shares the flock'd open file description between fork and exec, before O_CLOEXEC closes it, so the lock outlives drop(held) by a few microseconds. A short wait instead of Duration::ZERO, or asserting the release with a bounded retry, would make the test robust.

[2026-12-16T02:11:10Z · bob-cli-z1.7] DISCOVERED ISSUE (third corroboration, from the bob-cli-z1.7 conflict-repair gate): native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time failed once more in just check (RUST_TEST_THREADS=16, lib target: 10079 passed, 1 failed) while rebasing 8b95c813 onto b995d3e1, with the same name_busy panic at queued_names.rs:134. The rebase touched no highlights_ref code. On the unchanged tree it passed 3 of 3 isolated runs and a full bob-obsidian lib rerun (10080 passed). Consistent with note #2's Duration::ZERO re-lock racing a concurrent fork-before-exec; a bounded wait on the final re-lock would make it robust.

[2026-12-16T02:39:56Z · bob-cli-z1.land] DISCOVERED ISSUE (corroboration from the bob-cli-z1 land agent): native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time failed again in a full just check on bob-cli master b425618d (RUST_TEST_THREADS=16; bob-obsidian lib 10092 passed, 1 failed). It hit the same name_busy panic at queued_names.rs:134 ('free again once the first print installs'). Every other target passed. It passed alone right after (cargo test -p bob-obsidian --lib one_stem_is_named_by_one_print_at_a_time). Five bob-cli-z1 phases (z1.1, z1.2, z1.3, z1.5, z1.7) reported the same fail/pass pair on unrelated req birth-minute work. Still consistent with note #2: the Duration::ZERO re-lock after drop(held) races a concurrent fork-before-exec. A bounded wait on that final re-lock would settle it.

[2026-12-16T04:28:54Z · bob-cli-yz.land] DISCOVERED ISSUE: flaky native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time (added by this epic's 5b33adc46, bob-cli-z0.3) failed with name_busy ('another print of post_261213 is still running on this host') once each in full just check/just test runs of three independent bob-cli-yz phases (bob-cli-yz.3 note #4, bob-cli-yz.4 note #3, bob-cli-yz.5 note #2) on 2026-12-15, then passed 3/3 alone on the unchanged tree each time. Same failure your own phases proposed (bob-cli-z0.6, bob-cli-z1.1/.5/.7 notes). Likely cause: host-wide print lock shared across parallel tests or concurrent agents. Reported by the bob-cli-yz land agent; no separate task filed.

[2026-12-16T13:31:31Z · bob-cli-z0.land] LANDER TRIAGE of every PROPOSED FOLLOW-UP / DISCOVERED ISSUE (bob-cli-z0 land agent, 2026-12-16).

FIXED IN THIS LANDING (epic-caused):
- queued_names flake one_stem_is_named_by_one_print_at_a_time (epic notes #1-#5; z0.6 #1, z0.7 #5, z0.9 #3, z0.11 #3, z0.16 #11): the test's final re-lock used Duration::ZERO right after drop(held); a concurrently forked test child can hold the inherited flock fd until exec. Final re-lock now waits up to 5 s (src/native/highlights_ref/queued_names.rs). Production waits 300 s and is unaffected.
- Stale phase-staging allow(dead_code)/allow(unused_imports) from z0.2/z0.4/z0.5 (z0.2 note #1 handoff): removed; test-only read_all and album_family_digest re-export are now #[cfg(test)]; unused re-exports dropped. just check exit 0.

LEFT FOR THE LANDING TALE (epic-caused, still open): -S section prints join as default-options reading copies (z0.7 #3); per-target members/measure in live.targets and filtered rows (z0.6 #4, z0.14 #1); immediate Retry after a failed sheet print silently does nothing (z0.16 #4); Track sheet shows a Record badge on cold open (z0.16 #3); Prints row says unchanged while a refresh is pending after an edit (z0.16 #5, display half).

NEW TASKS (distinct, not epic-caused or out of scope): bob-cli-zk nested-vault skip wording (z0.1 #1); bob-cli-zl same-stem _N reread (z0.3 #1); bob-cli-zm show VERSION completion scoping (z0.6 #5); bob-cli-zn history verifies every kept file (z0.8 #2, z0.6 #6); bob-cli-zo ref create album keep-first +912 ms / per-record index walks (z0.8 #3, z0.16 #7); bob-cli-zp album sheet numbers >300 ms and album diff timing (z0.16 #5 perf half, z0.10 #2); bob-cli-zq per-target elsewhere (z0.7 #2); bob-cli-zr ref create -f overwrite keep decision (z0.9 #2); bob-cli-zs empty diff markers (z0.10 #3); bob-cli-zt prose diff -s vs TO (z0.10 #4); bob-cli-zu recover story/embeds (z0.11 #4); bob-cli-zv list JSON names kept source paths (z0.12 #2); bob-cli-zw docs:check cache race flake (z0.14 #2; related bob-cli-wx); bob-cli-zx inert prose version sheet (z0.15 #1); bob-cli-zy prose sheet stale-answer race (z0.15 #2); bob-cli-zz renamed-with-equal-title in prose diff engine (z0.15 #3; pre-existing prose engine, prose had to stay byte-identical); bob-cli-100 live e2e for version sheet/strip (z0.15 #4); bob-cli-101 album Changes since ignores unsaved editors (z0.15 #5); bob-cli-102 glossary:prose-snapshot broadening (z0.16 #2, memory); bob-cli-103 keep-vs-intake clock skew breaks joins (z0.16 #6).

CORROBORATED / ROUTED: z0.7 #4 proptest an_accepted_write_breaks_nothing -> +1 on bob-cli-zc with z0.7's seed (same test and assertion, different shrunk input). z0.4 #3 + z0.8 #1 parent-crumb readable-title projection cost (sase_blog keep 339 ms > 250) -> DISCOVERED ISSUE note on active epic bob-cli-87 (code from 87.3.1). z0.16 #10 -> existing bob-cli-s6, no new task.

DECLINED (already resolved): z0.5 #3 -U near_stems cost (fixed in z0.8: lazy near-stem suggestions + one RequestScope per capture); z0.6 #2 source_note_options (shipped by z0.7); z0.6 #3 capabilities (CAPABILITIES lists snapshots_v1, snapshot_write_v1, snapshot_diff_v1); z0.12 #1 prose e2e openPost reload flake (hardened by z0.13); z0.14 #3 coordination (z0.13 generalized proseSnapshotSheetEligible/openProseSnapshotSheet in place, so the cabinet + Snapshot button lights on every eligible card).

z0.16 note #1 'NO COMMIT (unexplained): agent killed' is superseded: the resumed z0.16 committed bob-cli edd11bf3c and bob-plugins 6f216e07.

[2026-12-16T15:09:44Z · bob-cli-z0.land--1] Release budgets (release binary, read-only on ~/bob, n=21 each, cargo build --release --bin bob exit 0 in 4m37s): vault-wide 'bob snapshots list -f json' p95=242.4ms mean=210.0ms min=191.6ms — OVER the 150ms budget; 'bob snapshots list sase_blog_zettel -f json' p95=156.6ms mean=144.4ms min=133.7ms — WITHIN the 200ms budget.

[2026-12-16T15:09:58Z · bob-cli-z0.land--1] Tale verified and epic closed. just check green (monitor 4wn6yw, exit 0). All 16 phases z0.1-z0.16 verified closed. Tale commits: bob-cli f029624b3 (section options, per-target drift) on 93eeda0d4 (queued_names flake fix, stale allow(dead_code) removal) over edd11bf3c docs base; bob-plugins aa9b0421 landing (chips, headers, retry, species, prints). Lander fixed the queued_names re-lock flake (5s bounded wait) and removed stale phase-staging allow(dead_code)/unused_imports. Post-epic drift reviewed: agents, capture percent-o and req birth-minute commits do not touch snapshots, vault Git, or note walkers. Triage: tasks bob-cli-zk through bob-cli-103 filed, +1 on bob-cli-zc, DISCOVERED ISSUE on bob-cli-87, remainder declined as resolved. Tale fixes: (1) -S section prints record sorted section: options and never satisfy default-copy dedupe, with CLI test + chip word; (2) per-target members/measure on live.targets and readings via Scopes/measure.rs, single-note subjects omit them, with unit + plugin fixture tests; (3) failed sheet print releases the printing mark at once with Notice on busy Retry; (4) tracks/ pages classify as Track on cold open; (5) stale cached unchanged never shown while a refresh/preview is pending. Release budgets on ~/bob (n=21, read-only): vault-wide list -f json p95 242.4ms (OVER 150ms budget), sase_blog_

… and 135 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-z0.1](bob-cli-z0.1.md) | Vault Git writes never escape to an enclosing repository | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.10](bob-cli-z0.10.md) | Kind-aware bob snapshots diff | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.11](bob-cli-z0.11.md) | Exact-match vault-Git backfill with bob snapshots recover | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.12](bob-cli-z0.12.md) | Shared SnapshotService in bob-ledger-tools | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.13](bob-cli-z0.13.md) | Universal gs and the species-aware Snapshot sheet | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.14](bob-cli-z0.14.md) | Snapshots cabinet on every eligible card | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.15](bob-cli-z0.15.md) | Contents-first version sheet and the Ref Card Printed-from strip | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.16](bob-cli-z0.16.md) | Docs, live recovery, live acceptance, and memory | ✓ closed | medium | 2026-12-15 | 1 | 2 |
| [bob-cli-z0.2](bob-cli-z0.2.md) | Shared write-once version store with a legacy prose union reader | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.3](bob-cli-z0.3.md) | A second same-day print never silently replaces a queued PDF | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.4](bob-cli-z0.4.md) | Source-set capture and kept-source rendering for single-note subjects | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.5](bob-cli-z0.5.md) | Kept-universe album loader and album-family subjects | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.6](bob-cli-z0.6.md) | Eligibility, derived history, and the read-only bob snapshots commands | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.7](bob-cli-z0.7.md) | Reading copies printed from any kept version, deduplicated per target | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.8](bob-cli-z0.8.md) | bob snapshots keep | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.9](bob-cli-z0.9.md) | bob ref create keeps a version first for every eligible kind | ✓ closed | small | 2026-12-15 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z0: Universal note snapshots: one archive-first engine for every note Bob prints [closed]"]
    n1["bob-cli-z0.1: Vault Git writes never escape to an enclosing repository [closed]"]
    n2["bob-cli-z0.10: Kind-aware bob snapshots diff [closed]"]
    n3["bob-cli-z0.11: Exact-match vault-Git backfill with bob snapshots recover [closed]"]
    n4["bob-cli-z0.12: Shared SnapshotService in bob-ledger-tools [closed]"]
    n5["bob-cli-z0.13: Universal gs and the species-aware Snapshot sheet [closed]"]
    n6["bob-cli-z0.14: Snapshots cabinet on every eligible card [closed]"]
    n7["bob-cli-z0.15: Contents-first version sheet and the Ref Card Printed-from strip [closed]"]
    n8["bob-cli-z0.16: Docs, live recovery, live acceptance, and memory [closed]"]
    n9["bob-cli-z0.2: Shared write-once version store with a legacy prose union reader [closed]"]
    n10["bob-cli-z0.3: A second same-day print never silently replaces a queued PDF [closed]"]
    n11["bob-cli-z0.4: Source-set capture and kept-source rendering for single-note subjects [closed]"]
    n12["bob-cli-z0.5: Kept-universe album loader and album-family subjects [closed]"]
    n13["bob-cli-z0.6: Eligibility, derived history, and the read-only bob snapshots commands [closed]"]
    n14["bob-cli-z0.7: Reading copies printed from any kept version, deduplicated per target [closed]"]
    n15["bob-cli-z0.8: bob snapshots keep [closed]"]
    n16["bob-cli-z0.9: bob ref create keeps a version first for every eligible kind [closed]"]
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
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n1 -.-> n3
    n1 -.-> n10
    n1 -.-> n15
    n2 -.-> n7
    n3 -.-> n8
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n8
    n6 -.-> n7
    n7 -.-> n8
    n9 -.-> n13
    n10 -.-> n15
    n11 -.-> n12
    n12 -.-> n13
    n13 -.-> n2
    n13 -.-> n3
    n13 -.-> n14
    n14 -.-> n15
    n15 -.-> n4
    n15 -.-> n16
    n16 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.1/README.md) | [bob-cli-z0.1](bob-cli-z0.1.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.10/README.md) | [bob-cli-z0.10](bob-cli-z0.10.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.11/README.md) | [bob-cli-z0.11](bob-cli-z0.11.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.12/README.md) | [bob-cli-z0.12](bob-cli-z0.12.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md) | [bob-cli-z0.13](bob-cli-z0.13.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.14/README.md) | [bob-cli-z0.14](bob-cli-z0.14.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.15](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md) | [bob-cli-z0.15](bob-cli-z0.15.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.16](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md) | [bob-cli-z0.16](bob-cli-z0.16.md) | 2 |
| [bbugyi200.athena.bob-cli-z0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md) | [bob-cli-z0.2](bob-cli-z0.2.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md) | [bob-cli-z0.3](bob-cli-z0.3.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.4/README.md) | [bob-cli-z0.4](bob-cli-z0.4.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md) | [bob-cli-z0.5](bob-cli-z0.5.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.6/README.md) | [bob-cli-z0.6](bob-cli-z0.6.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md) | [bob-cli-z0.7](bob-cli-z0.7.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md) | [bob-cli-z0.8](bob-cli-z0.8.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.9/README.md) | [bob-cli-z0.9](bob-cli-z0.9.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md) | [bob-cli-z0](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`72ba354`](https://github.com/bobs-org/bob-cli/commit/72ba35417effcde9eac8816cd1f4ef6a4f2ae9c9) | fix(vault-git): never commit, sync, or intake into a repository that encloses the vault | [bob-cli-z0.1](bob-cli-z0.1.md) | 2026-12-15 11:11:03 EST |
| bob-cli | [`3ff7cf4`](https://github.com/bobs-org/bob-cli/commit/3ff7cf468d2d9430b2c7f1fc26499dc594927bcf) | feat(snapshots): capture note source sets and verify prints from kept bytes | [bob-cli-z0.4](bob-cli-z0.4.md) | 2026-12-15 11:43:59 EST |
| bob-cli | [`855d292`](https://github.com/bobs-org/bob-cli/commit/855d292bd5d4a07bd71e5f29772b91eec0896637) | feat(snapshots): extract a shared write-once version store with a legacy prose union reader | [bob-cli-z0.2](bob-cli-z0.2.md) | 2026-12-15 11:51:56 EST |
| bob-cli | [`5b33adc`](https://github.com/bobs-org/bob-cli/commit/5b33adc464dcc2d62359a79ef85913ef9989b674) | fix(ref): never silently replace a queued same-day snapshot PDF | [bob-cli-z0.3](bob-cli-z0.3.md) | 2026-12-15 12:03:06 EST |
| bob-cli | [`36c7ed8`](https://github.com/bobs-org/bob-cli/commit/36c7ed81cd36eeb8462034ef77cf8a0835a4c780) | feat(snapshots): keep an album as one subject and print it from kept files only | [bob-cli-z0.5](bob-cli-z0.5.md) | 2026-12-15 13:28:12 EST |
| bob-cli | [`6a4dbb6`](https://github.com/bobs-org/bob-cli/commit/6a4dbb6764055ba8fd9a5375ae19737d487da157) | feat(snapshots): add eligibility, derived history, live drift, and read-only bob snapshots list/show/check | [bob-cli-z0.6](bob-cli-z0.6.md) | 2026-12-15 15:50:32 EST |
| bob-cli | [`4e446ee`](https://github.com/bobs-org/bob-cli/commit/4e446ee20764b9967a9afac32b604f9e6c3bf610) | feat(snapshots): add kind-aware bob snapshots diff with snapshot\_diff\_v1 JSON | [bob-cli-z0.10](bob-cli-z0.10.md) | 2026-12-15 17:26:48 EST |
| bob-cli | [`9afe5a6`](https://github.com/bobs-org/bob-cli/commit/9afe5a6ba499f93f5c58d16e288f4c5d646e2cba) | feat(snapshots): print reading copies from any kept version, one per (version, target, options) | [bob-cli-z0.7](bob-cli-z0.7.md) | 2026-12-15 18:16:24 EST |
| bob-cli | [`d2f0984`](https://github.com/bobs-org/bob-cli/commit/d2f0984c6205aefa45fed1477a79bca19a006ece) | feat(snapshots): add bob snapshots recover for exact vault-Git backfill of reading copies | [bob-cli-z0.11](bob-cli-z0.11.md) | 2026-12-15 18:46:45 EST |
| bob-cli | [`c8a1ebc`](https://github.com/bobs-org/bob-cli/commit/c8a1ebc92af4f3b1cf88f562c1c289e39d7bfa23) | feat(snapshots): add bob snapshots keep to freeze, publish, commit, and print a note version | [bob-cli-z0.8](bob-cli-z0.8.md) | 2026-12-15 22:14:27 EST |
| bob-plugins | [`bob-plugins@d7234c0`](https://github.com/bobs-org/bob-plugins/commit/d7234c00767bac11e7c3d0223e41855e4b3c9231) | feat(snapshots): share one SnapshotService in Ledger Tools for every note | [bob-cli-z0.12](bob-cli-z0.12.md) | 2026-12-15 22:57:34 EST |
| bob-plugins | [`bob-plugins@671e634`](https://github.com/bobs-org/bob-plugins/commit/671e6343919c3ac9ea5b06c2ad3ef8b232815cb6) | feat(snapshots): show the Snapshots cabinet on every eligible card | [bob-cli-z0.14](bob-cli-z0.14.md) | 2026-12-15 23:33:12 EST |
| bob-cli | [`02f9dc3`](https://github.com/bobs-org/bob-cli/commit/02f9dc3625b90c33de42eb025ec54a9ae4a52e7d) | feat(ref): keep a snapshot version before bob ref create prints any eligible note | [bob-cli-z0.9](bob-cli-z0.9.md) | 2026-12-15 23:35:13 EST |
| bob-plugins | [`bob-plugins@3b532cd`](https://github.com/bobs-org/bob-plugins/commit/3b532cd4a4dba01e713cff2b4151815c54c0741e) | feat(snapshots): open the species-aware Snapshot sheet on every eligible note | [bob-cli-z0.13](bob-cli-z0.13.md) | 2026-12-15 23:45:48 EST |
| bob-plugins | [`bob-plugins@dc00557`](https://github.com/bobs-org/bob-plugins/commit/dc0055726a3440a70f25e80f4ea91a4b552887e1) | feat(snapshots): open every kind's kept version in an inert, Contents-first version sheet and add the Ref Card Printed-from strip | [bob-cli-z0.15](bob-cli-z0.15.md) | 2026-12-16 00:13:48 EST |
| bob-cli | [`edd11bf`](https://github.com/bobs-org/bob-cli/commit/edd11bf3c9857b94e0bf9082533e54e71f4b0c02) | docs(snapshots): distinguish kept versions from reading copies across Bob | [bob-cli-z0.16](bob-cli-z0.16.md) | 2026-12-16 07:52:38 EST |
| bob-plugins | [`bob-plugins@6f216e0`](https://github.com/bobs-org/bob-plugins/commit/6f216e074a2eb4a9e4178c6fe9da94492cc82303) | docs(ledger-tools): explain the Snapshots cabinet and reading copies | [bob-cli-z0.16](bob-cli-z0.16.md) | 2026-12-16 07:53:13 EST |
| bob-cli | [`93eeda0`](https://github.com/bobs-org/bob-cli/commit/93eeda0d476d91865db4b1c70b149a6a32cc60a1) | fix(snapshots): steady the queued-names lock test and retire stale phase allowances | [bob-cli-z0](README.md) | 2026-12-16 08:33:58 EST |
| bob-cli | [`f029624`](https://github.com/bobs-org/bob-cli/commit/f029624b3f22ec54d145a957ffb1bdd9fed9aed2) | feat(snapshots): land universal note snapshots tale (section options, per-target drift) | [bob-cli-z0](README.md) | 2026-12-16 09:42:30 EST |
| bob-plugins | [`bob-plugins@aa9b042`](https://github.com/bobs-org/bob-plugins/commit/aa9b04214c9c27005fb85f938aa74c2c6b51a421) | feat(ledger-tools): land universal snapshots tale (chips, headers, retry, species, prints) | [bob-cli-z0](README.md) | 2026-12-16 09:43:21 EST |
| bob-cli--plans | [`bob-cli--plans@4268e59`](https://github.com/bobs-org/bob-cli--plans/commit/4268e592a1c998fa58fa21a09438966c69c2b6e2) | docs(plans): mark universal\_note\_snapshots done on epic close | [bob-cli-z0](README.md) | 2026-12-16 10:11:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.3][1] | Need the epic scope to judge whether the queued_names flake belongs to it | 1 |
| read-by | [agent:bob-cli-yz.land][2] | Check if the queued_names flake is already noted on the epic that added the test | 1 |
| read-by | [agent:bob-cli-z0.11][3] | Confirm the snapshots epic owns the queued_names lock test before adding a DISCOVERED ISSUE note | 2 |
| read-by | [agent:bob-cli-z0.13][4] | check sibling phase statuses and notes | 1 |
| read-by | [agent:bob-cli-z0.16][5] | Collect closing-note measurements and verification for the finish budget table | 1 |
| read-by | [agent:bob-cli-z0.2][6] | see sibling phase statuses to avoid conflicting edits | 2 |
| read-by | [agent:bob-cli-z0.3][7] | Epic context and sibling phase statuses | 1 |
| read-by | [agent:bob-cli-z0.4][8] | Check sibling phase status for epic | 1 |
| read-by | [agent:bob-cli-z0.5][9] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.6][10] | Check sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.7][11] | Check sibling phase statuses and notes | 1 |
| read-by | [agent:bob-cli-z0.land][12] | Need the parent link | 2 |
| read-by | [agent:bob-cli-z1.5][13] | conflict-repair gate failure: check whether one_stem_is_named_by_one_print_at_a_time is a known pre-existing failure | 1 |
| read-by | [agent:bob-cli-z1.7][14] | Check existing notes for queued_names flake | 3 |
| read-by | [agent:research.61.gem][15] | Verify full evidence, notes, and reproducibility for impact ranking | 1 |
| read-by | [agent:research.61.mus][16] | Check overlap with y4 save-race scope for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.11/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.4/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.6/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z1.5/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z1.7/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.61.gem/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.61.mus/README.md

<!-- sase:referenced-by:end -->
