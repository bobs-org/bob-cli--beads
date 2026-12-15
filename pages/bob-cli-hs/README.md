# Bead: bob-cli-hs — Repair stale docs README contract-table SHA256 test after schema 16

[Bead Pages](../README.md) / bob-cli-hs

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +6 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-hn.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.6.1.land.md) · **Size:** small
**Created:** 2026-11-06 00:43:15 EST

## Previously Closed

> ↺ Closed 2026-11-17T16:06:36Z · done
>
> Verified obsolete during 2026-11-17 task-bead triage
>
> Reopened 2026-11-30T20:00:34Z by a +1 from @bob-cli-s8.3.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ho][1] | Closed checklist rollout changed the README schema row that invalidates the old snapshot hash |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ho/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-hn.6.1.4 note #1. On clean bob-cli 3fe50bc75ef4b6c7ef35d878b4f881b7df1d2128, uv run --project tools/docs python -m pytest tools/docs/tests/test_contracts.py::test_readme_table_matches_original_contract_index_snapshot -q fails: actual 96a429d5f5b7eb02484e4806dac0ca688e41858e3187dfbdb26ad994a6107e4a, expected fedc20a035e78ecfd201ce2462d2eccb1683046f66c749477949287aade4fe72. Commit 81e0d0c2 (closed bob-cli-ho) legitimately changed the generated freshness contract row from JSON schema 15 to 16 but left the frozen table digest. Read docs memory before changes. Replace the obsolete migration snapshot assertion with a meaningful current registry/generated-table invariant, or deliberately update its baseline while explaining why a fixed hash is still useful; preserve existing generated-drift coverage. Run the focused contracts suite and docs gate. This is independent of the successor verdict feature.

---

\## CI failure

- **Node:** `tools/docs/tests/test_contracts.py::test_readme_table_matches_original_contract_index_snapshot`

Deterministic SHA256 comparison of committed table bytes against an unchanged literal; independently reproduces the phase clean-base failure at 232e94bb.

## Notes

[2026-11-06T10:24:35Z · bob-cli-hg.6.1.land] Fresh independent confirmation on fcc4efa5: just docs-check completed with only test_readme_table_matches_original_contract_index_snapshot failing (446 passed, 1 skipped); all earlier docs gates passed. No implementation files were edited in this landing review. This supplements the +1 and triages hg.6.1.2 #3, .3 #1, .4 #1.

[2026-11-06T21:27:51Z · bob-cli-hg.12.1.land] Observation from the bob-cli-hg.12.1 landing: commit b6a96243 (bob-cli-hg.12.1.3, gmail-drafts) already changed README_TABLE_SHA256 in tools/docs/tests/test_contracts.py from fedc20a0… to 96a429d5…, the baseline-update branch of this task's remediation, but without the explanation the description asks for. At master 4fd782a3 plus landing edits, just docs-check passes every gate (447 passed, 1 skipped). Phases hg.12.1.1/.2/.3 PROPOSED FOLLOW-UP notes about this failure were filed before that fix and need no new task. Remaining triage question: keep the frozen-hash assertion (and explain it) or replace it with a generated-table invariant.

[2026-11-06T22:48:14Z · bob-cli-hg.land] Gmail landing (bob-cli-hg.land): no longer reproduces. Commit b6a96243 (bob-cli-hg.12.1.3) refreshed README_TABLE_SHA256 in tools/docs/tests/test_contracts.py to 96a429d5…; just docs-check on master d5e49b17 plus landing edits passed all gates (447 passed, 1 skipped). Proposals bob-cli-hg.7 #3, hg.8 #2, hg.9 #1, hg.11 #1, and hg.14 #1 were declined as resolved. Ready for the owner to close.

[2026-11-17T16:06:36Z · 1dh] Obsolete: b6a96243 (2026-11-06 17:41Z, after the 16:55Z +1) refreshed README_TABLE_SHA256 and later commits keep it current; test_contracts.py passes at f6924787. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-hl.3.1.land` · 2026-11-06 01:29:15 EST
> **Observed since:** 2026-11-06 01:02:14 EST
>
> Landing reproduction by bob-cli-hl.3.1.land on master 6af313b4 plus merge-in landing edits: just docs-check fails only tools/docs/tests/test_contracts.py::test_readme_table_matches_original_contract_index_snapshot (got 96a429d5…, expected fedc20a0…); docs/README.md last changed in 81e0d0c2, untouched by epic bob-cli-hl.3.1. Triages bob-cli-hl.3.1.5 note #1.

> **+1** by `bob-cli-hg.6.1.land` · 2026-11-06 05:21:44 EST
> **Observed since:** 2026-11-06 05:08:37 EST
>
> Landing bob-cli-hg.6.1 on fcc4efa5 triages hg.6.1.2 note #3, .3 note #1, and .4 note #1: the unchanged README contract-table SHA256 assertion is the same defect as this task. All three phases reported clean-base reproduction; current docs table and test have the same fixed digest mismatch. This records their impact, not a new completed full-gate result.

> **+1** by `bob-cli-hj.land` · 2026-11-06 07:39:52 EST
> **Observed since:** 2026-11-06 07:00:08 EST
>
> Landing review of epic bob-cli-hj on master 7825a98f: just docs-check passes lint, build, URLs, lychee, search smoke, tutorial, and media, then fails only tools/docs/tests/test_contracts.py::test_readme_table_matches_original_contract_index_snapshot (got 96a429d5…, expected fedc20a0…); the same node fails on the clean tree with the lander's docs edits stashed. Triages bob-cli-hj.6 PROPOSED FOLLOW-UP note #2 (the mounted Bob CLI contract snapshot failing in the Mac docs-check).

> **+1** by `bob-cli-hl.5.1.land` · 2026-11-06 07:40:49 EST
> **Observed since:** 2026-11-06 07:27:01 EST
>
> bob-cli-hl.5.1 lander (proposal from bob-cli-hl.5.1.5 #1): reproduced on clean bob-cli master 7825a98f with 'cd tools/docs && uv run --frozen pytest -q tests/test_contracts.py -k readme_table' -> 1 failed (actual 96a429d5..., expected fedc20a0...). The merge-in Mac epic touched no bob-cli files; failure blocks both repos' just docs-check.

> **+1** by `bob-cli-hn.land` · 2026-11-06 11:55:07 EST
> **Observed since:** 2026-11-06 11:22:35 EST
>
> bob-cli-hn.land (proposed by bob-cli-hn.7 note #1): reproduced on bob-cli master ec39e1a0 with 'uv run --project tools/docs python -m pytest -q tools/docs/tests/test_contracts.py -k readme_table' -> 1 failed (actual 96a429d5f5b7eb02484e4806dac0ca688e41858e3187dfbdb26ad994a6107e4a vs pinned fedc20a0...). just check (fmt/clippy/cargo test) passes 9135/0 on the same tree; only docs-check is red.

> **+1** by `bob-cli-s8.3.1.land` · 2026-11-30 15:00:34 EST
> **Observed since:** 2026-11-30 15:00:34 EST
>
> Proposed by bob-cli-s8.3.1.4 note #2. Fresh reproduction on master 392d62ed: uv run --project tools/docs python -m pytest tools/docs/tests/test_contracts.py::test_readme_table_matches_original_contract_index_snapshot -q fails, actual b312ee997621c35207ee87fef793c1b911cc5959ee1c56b0456df809bd187b55 versus expected cdb8f61718143f1225f9b30927e8b6347fea00620b67f32a6be024ba1c9e3b2c. aeb79b84 (bob-cli-sd.1) changed the generated README contract table without this snapshot baseline; no s8.3.1 commit touches either file. Same frozen-table-hash defect/remediation as this task, after its 2026-11-17 close. Also routing causal ownership to active epic bob-cli-sd.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hs: Repair stale docs README contract-table SHA256 test after schema 16 [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:195--code][1] | Confirm the existing README snapshot failure tracker remains ready under separate branch | 1 |
| read-by | [agent:bob-cli-hg.12.1.land][2] | Need the candidate README contract-table snapshot report | 1 |
| read-by | [agent:bob-cli-hg.8--1][3] | Confirm the existing task tracks the clean-base docs snapshot failure before recording phase evidence | 1 |
| read-by | [agent:bob-cli-hg.land][4] | Check whether the clipboard and README-digest trackers are already resolved on master for Gmail landing triage | 2 |
| read-by | [agent:bob-cli-hj.land][5] | Need the candidate report to judge duplicate for bob-cli-hj follow-up triage | 1 |
| read-by | [agent:bob-cli-hl.3.1.land][6] | Need the candidate report to judge duplicate status | 1 |
| read-by | [agent:bob-cli-hn.6.1.land--1][7] | Recheck the existing tracker for the unchanged docs README snapshot failure | 2 |
| read-by | [agent:bob-cli-hn.land][8] | Check status of tracker referenced by bob-cli-hn child follow-ups | 1 |
| read-by | [agent:bob-cli-hn.land--4][8] | Verify corroborated resolved follow-up status for epic closeout note | 1 |
| read-by | [agent:bob-cli-on.6.1.3][9] | Cite existing bead for README contract-table SHA256 drift | 1 |
| read-by | [agent:bob-cli-sd.2][10] | Need to confirm the existing task tracks this README contract-table snapshot failure before citing it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.195.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.12.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hg.8.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hl.3.1.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.6.1.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-on.6.1.3/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.2/README.md

<!-- sase:referenced-by:end -->
