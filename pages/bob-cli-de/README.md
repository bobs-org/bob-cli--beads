# Bead: bob-cli-de — Catalog protocol-1 CLI test still expects 54 entries after themes split added entry 55

[Bead Pages](../README.md) / bob-cli-de

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-dd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dd.land.md) · **Size:** small
**Created:** 2026-10-27 20:29:27 EDT · **Closed:** 2026-11-17 11:06:01 EST

## Previously Closed

> ↺ Closed 2026-10-28T15:18:37Z · done
>
> (none)
>
> Reopened 2026-11-04T00:12:07Z by a +1 from @bob-cli-gl.5.1.2

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-db][1] | Catalog row added by closed db landing commit 0a896a45; CLI assertion missed |
| related | [bead:bob-cli-dd.3][2] | Phase note 1 proposed this unrelated follow-up |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-db/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dd/bob-cli-dd.3.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-dd.3 note #1 during theme-rename byte-preservation work. On clean bob-cli 0421192684d525f556f44aa35a6e5ff61ef3660b, cargo test --test cli catalog::protocol_1_parses_with_schema_version_one -- --exact --nocapture fails at tests/cli/catalog.rs:42: actual 55, expected 54. Commit 0a896a45 (closed epic bob-cli-db) added themes-split to src/native/catalog/table.rs and updated src/native/catalog/tests.rs counts to 55, but missed this separate CLI assertion. The dd commit changes only rename.rs and themes_rename.rs. Update the CLI contract assertion to the intentional current catalog shape and verify the themes-split row plus protocol invariants, then run the focused catalog CLI suite and just check. This is a bounded stale test expectation, not a catalog feature or protocol version change. Same-type and all-type searches, last-week task sweeps, and all 11 in-progress epic descriptions found no semantic duplicate or credible active causal owner.

---

\## CI failure

- **Node:** `tests/cli/catalog.rs::protocol_1_parses_with_schema_version_one`

Deterministic 55-versus-54 assertion: source catalog and lib test deliberately contain 55 entries after 0a896a45, while the CLI test remains pinned to 54. Independently reproduced during landing; phase dd.3 also reproduced on its clean base.

## Notes

[2026-10-28T01:05:42Z · bob-cli-dd.land--2] Fresh B3 verification evidence (2026-10-28): the required just check run (monitor m97qqcmn090r) exited 101. The CLI target failed only at tests/cli/catalog.rs:42 in catalog::protocol_1_parses_with_schema_version_one: actual 55, expected 54. The target reported 2,318 passed and 1 failed. This is the same catalog-count defect from db commit 0a896a45 and remains owned by bob-cli-de; no B3 rename change caused it.

[2026-10-28T15:18:37Z · bob-cli-df.land] Catalog protocol-1 verified at bob-cli 8852f7bf (origin 8f311dab is docs-only glossary change, no leaf): cargo test --test cli catalog 20 passed, including protocol_1_parses_with_schema_version_one asserting 55 entries with themes-split ID and path ["themes","split"], schema_version 1, protocol 1, features [clicolor-force,progress-env,run-receipt]. Retains themes-split and protocol checks; no new leaf.

[2026-11-04T01:04:41Z · bob-cli-gm.1.1.land] Triage of PROPOSED FOLLOW-UP from bob-cli-gm.1.1.4 note #2: the reported 69-versus-67 catalog assertion mismatch is repaired in landed dd90f8c7 (bob-cli-gn), which updates both src/native/catalog/tests.rs document_shape counts and tests/cli/catalog.rs protocol_1 count to 69 and checks attachments-import/origin identities. Current master 734214e9 contains that commit. No new duplicate task or stale reproduction +1; this is source-inspection resolution evidence, pending current test confirmation.

[2026-11-04T01:39:24Z · bob-cli-gl.5.1.land] Resolution evidence from bob-cli-gl.5.1 landing triaging phase gl.5.1.2 notes #1-2: reviewed dd90f8c7 on ddb0a73f; both src/native/catalog/tests.rs and tests/cli/catalog.rs intentionally assert 69 with attachments-import/origin identities. No stale failure +1 or new duplicate. Current just check cannot reach tests because unrelated task-split lint errors from 734214e9 stop clippy; those are routed to active bob-cli-go. Focused catalog confirmation is running separately.

[2026-11-04T01:41:32Z · bob-cli-gl.5.1.land] Current-tree confirmation for the gl.5.1.2 follow-up: cargo test -q -p bob-obsidian --test cli catalog::protocol_1_parses_with_schema_version_one passes 1/1 on ddb0a73f after dd90f8c7. The lib count assertion was also updated in that commit; full just check remains blocked earlier by unrelated go.3 lint failures.

[2026-11-04T03:51:03Z · bob-cli-gm.land] Resolution evidence from bob-cli-gm.land for proposing bead bob-cli-gm.1.1.4 note #2: inspected dd90f8c7 and ebedfca8 on current 66828cfd. Both lib document_shape and CLI protocol_1 count assertions are now 70, with the task-split catalog entry and completion metadata. The 69-versus-67 report is obsolete. gm.2 note #2 records a later monitored just check pass. No new task or stale failure +1; this is source/history corroboration, not a new runtime reproduction.

[2026-11-06T10:23:14Z · bob-cli-hg.6.1.land] Resolution evidence from bob-cli-hg.6.1 landing: proposing phase hg.6.1.1 note #1 and .2 note #2 refer to the 73-vs-72 failure. Current fcc4efa5 has matching 75-entry CLI/lib assertions after b70a8fbf and fcc4efa5 added save/list and repaired the base count. No stale failure +1 or new task; this records source/history evidence pending completion of this landing gate.

[2026-11-06T10:27:18Z · bob-cli-hg.6.1.land] Runtime confirmation for hg.6.1.1 #1 and hg.6.1.2 #2: completed just check run dffe775a90af653215b67f14325a396b on unchanged fcc4efa5 passes catalog::protocol_1_parses_with_schema_version_one. The 73-vs-72 proposal is resolved by the later save/list commits; no new failure +1.

[2026-11-17T16:06:01Z · 1dh] Obsolete: catalog::protocol_1_parses_with_schema_version_one passes at f6924787 (CLI and lib counts agree at 103); the stale-count failures cited by the +1s were updated by later catalog commits. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-gl.5.1.2` · 2026-11-03 19:12:07 EST
> **Observed since:** 2026-11-03 19:12:07 EST
>
> Repro on bob-cli 6650faa3 clean base (5.1.2 changes stashed): cargo test -p bob-obsidian --test cli catalog::protocol_1_parses_with_schema_version_one FAILED (left 69, right 67); cargo test -p bob-obsidian --lib native::catalog::tests::document_shape FAILED (left 69, right 67). Same stale-count pattern as de (was 55 vs 54): catalog grew again and both the CLI and lib shape assertions missed the update.

> **+1** by `bob-cli-hl.3.1.3--6` · 2026-11-05 23:37:18 EST
> **Observed since:** 2026-11-05 23:30:00 EST
>
> Independent reproduction on clean pre-execution HEAD 12262fb29655d1efba1639db2c5883d98302e3d59 and the current implementation (monitors cse8a3qgj8n1 and brcp0cs9n851): tests/cli/catalog.rs::protocol_1_parses_with_schema_version_one fails identically with actual 73, expected 72. This confirms the catalog protocol-1 count assertion is stale on both trees.

> **+1** by `bob-cli-hl.3.1.land` · 2026-11-06 01:29:11 EST
> **Observed since:** 2026-11-06 01:02:14 EST
>
> Landing reproduction by bob-cli-hl.3.1.land on master 6af313b4 plus merge-in landing edits: just check fails tests/cli/catalog.rs::protocol_1_parses_with_schema_version_one with 73 actual vs 72 expected (gmail shell added the 73rd entry, see bob-cli-hg note #2). Triages bob-cli-hl.3.1.3 note #2, hl.3.1.4 note #1, hl.3.1.5 note #2.

> **+1** by `bob-cli-jt.land` · 2026-11-10 19:14:22 EST
> **Observed since:** 2026-11-10 19:04:37 EST
>
> Triage of bob-cli-jt.1 note #3: current land check 31d25bfee9dd8db6b2887c2a6f3d7f41 on bob-cli 4c1f7dde again fails catalog::protocol_1_parses_with_schema_version_one. Source review identifies a2809a1d (active bob-cli-ji.2): gcal-note was added to catalog/table.rs, while tests/cli/catalog.rs:42 remains at 88. Added DISCOVERED ISSUE to bob-cli-ji as the active causal owner; this corroborates the same stale exact-count defect rather than creating another task.
>
> **References:** file:explicit:5d919abc2555b8f911456244

## References

- file:explicit:5d919abc2555b8f911456244

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-de: Catalog protocol-1 CLI test still expects 54 entries after themes split added entry 55 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-db.land][1] | Check status of related catalog assertion follow-up | 1 |
| read-by | [agent:bob-cli-df.1][2] | Confirm original issue and acceptance evidence for the assigned phase | 1 |
| read-by | [agent:bob-cli-e7.1--1][3] | Need whether catalog protocol-1 failure is already tracked | 1 |
| read-by | [agent:bob-cli-gm.1.1.4--1][4] | Need to confirm whether the existing catalog protocol count task tracks this clean-base check failure | 1 |
| read-by | [agent:bob-cli-hg.6.1.1--1][5] | Need to confirm the existing CLI catalog-count failure tracker | 1 |
| read-by | [agent:bob-cli-hl.3.1.3--6][6] | Need to determine whether the existing catalog-count task covers the clean-base schema count mismatch | 1 |
| read-by | [agent:bob-cli-hl.3.1.land][7] | Need the candidate report to judge duplicate status | 1 |
| read-by | [agent:bob-cli-jt.1][8] | Check if this task bead tracks the catalog protocol test failure seen in jt.1 verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-db.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-df.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-e7.1.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gm.1.1.4.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hg.6.1.1.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hl.3.1.3.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hl.3.1.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-jt.1/README.md

<!-- sase:referenced-by:end -->
