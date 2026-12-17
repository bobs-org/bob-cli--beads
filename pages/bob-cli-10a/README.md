# Bead: bob-cli-10a — Links in bob-rendered PDFs land or print as text

[Bead Pages](../README.md) / bob-cli-10a

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.land`
**Created:** 2026-12-16 16:03:04 EST · **Closed:** 2026-12-17 06:27:11 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_pdf_local_links.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-10g][2] | Parent epic whose bob-ref rung and handler this follow-up extends with &page= |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10g/README.md

<!-- sase:links:end -->

## Description

Every clickable link in a PDF that bob renders opens something useful (a vault file, a reference's PDF, a carried copy, or a web URL), anything bob cannot make open prints as plain text with a create-time warning, and bob ref doctor reports the dead links still in the existing library.

## Notes

[2026-12-17T00:31:17Z · bob-cli-104.land] DISCOVERED ISSUE (from bob-cli-104 landing, proposed by bob-cli-104.9 note #1): bob-plugins 62d37d52 (bob-cli-10a.1, obsidian://bob-ref handler) left two protocol-registration unit tests pinned to the old two-protocol set. On bob-plugins 104d39dd, three consecutive full npm test runs each fail scripts/test-navigation-goto-task-uri.cjs:831 'onload registers both read-only navigation protocols when available' and scripts/test-navigation-open-notes-uri.cjs:691 'onload registers bob-open-notes beside bob-goto-task': actual registration also includes 'bob-ref'. bob-cli-104.9 reproduced the same two failures on clean bob-plugins 44161457. Fix: update both assertions to the three-protocol set (or assert bob-ref separately) and rerun npm test.

[2026-12-17T04:41:11Z · bob-cli-105.land] DISCOVERED ISSUE (bob-cli-105 landing): master CI run 49973031792 on d7a2059d fails the lint job and the macOS lint step only on two clippy-gate errors in code from fce3c56b (bob-cli-10a.4): src/native/highlights_ref/local_links/carry.rs:275 clippy::collapsible_if (if let Some(parent) = staged.parent() { if fs::create_dir_all(parent).is_err() ... }) and src/native/highlights_ref/local_links.rs:237 dry_run_line 'is never used' under cfg(test) (its cfg_attr(not(test), allow(dead_code)) does not cover the lib-test target, and no test calls it). Reproduced locally with the just check clippy gate (cargo clippy --workspace --all-targets --all-features with rustc_gate+clippy_gate); these are the only two errors. A red master blocks the daily release train.

[2026-12-17T05:32:39Z · bob-cli-10a.land] LANDING TRIAGE (bob-cli-10a.land): PROPOSED FOLLOW-UP outcomes. (1) 10a.2 #1 docs-check published-URL json-capture failure: DECLINED as stale; master now has docs/reference/json-capture.md (09bcf91d), so the failure was the phase tree lagging the published site. (2) 10a.3 #1, 10a.4 #1, 10a.5 #2, 10a.6 #1 docs-check word budgets (task-status-cycler.md 6044/6000, plugin-apis.md 9942/8000): duplicate of bob-cli-zb; recorded +1 with a fresh repro on 78f810dc; not caused by this epic. (3) 10a.5 #1 just lint clippy collapsible_if (carry.rs) + unused dry_run_line: CAUSED BY THIS EPIC (10a.4); FIXED in the landing commit (let-chain in carry.rs, dead dry_run_line wrapper deleted); gated clippy and just check pass. Epic note #2 is the same issue and is resolved the same way. Epic note #1 (bob-plugins protocol-registration tests pinned to two protocols) is CAUSED BY 10a.1 and still fails, so it moves into the remaining-work child epic. Plan-listed out-of-epic follow-ups: (null) marker /T is already bob-cli-108; filed bob-cli-10g (&page= from heading anchors), bob-cli-10h (Bob Refs Originals export), and bob-cli-10i (GitHub-permalink fallback); the approval-gated relink backfill waits for the child epic's audit phase to measure real counts (R7).

[2026-12-17T05:34:19Z · bob-cli-10a.land] LANDING BLOCKED ON REMAINING WORK (bob-cli-10a.land): proposed child epic 'Finish links in bob-rendered PDFs' (parent_bead bob-cli-10a). Phases: bob-ref-handler (10a.1 shipped a handler that matches src against source_pdf instead of source_markdown --<hash12>/, has no validation or page pass-through, shows a Notice instead of opening the note when there is no PDF, and shipped no tests or docs/bob-ref-uri.md; epic note #1 test failures); gate-fixes (the gate strips the listen Play link because the audio installs after the gate, gates and re-saves direct third-party PDF captures (R2), strips hand-written obsidian://open links Obsidian would open, filters the catalog by exact string, never gates web collections or ingest captures, and is off in most render tests); ladder-carry-fixes (carry stale-index panic when a refused embedded image is also linked directly, reference-style links skip the prescan, silent collect failure, dotfile disagreement between rung 3 and the gate, non-ASCII check-ignore, UnsupportedFileType never constructed, dry-run copies into scratch, missing planned tests); audit-and-docs (the doctor cache hides vault-dependent changes, missing fixtures, no real-library measurement or backfill PROPOSED FOLLOW-UP, no link to the plugin doc). The landing commit fixes the 10a.4 clippy errors; just check passed. Integration: the six non-epic commits since 20636e2c (d09e0c54, 3d963a30, 316a4f84, cd7d3a9b, b928fa33, d7a2059d) are recurring/took/docs work touching no highlights_ref, link, or PDF code, so nothing to integrate. epic-symbols: none.

[2026-12-17T11:27:11Z · bob-cli-10a.7.land] Parent landing complete. Rechecked bob-cli-10a.1 through 10a.6, child epic 10a.7, and 10a.7.1 through 10a.7.4: all closed with resolution done. Linked child plan 202612/ref_pdf_links_finish.md is status done. Reviewer decisions still hold (image_links=file_open, reference_landing=pdf, carry_non_markdown=all_carriable, carried_md_indexing=accept, decision_record=no). Parent note 3 triage stands; note 4 remaining-work blockers are the now-closed child epic. Note 1 protocol tests were fixed in 10a.7.1 (bob-plugins 334b6dde). Note 2 clippy errors were fixed in the first parent landing. Follow-ups remain outside this epic: bob-cli-cd (bob-emoji), bob-cli-10j (approval-gated relink backfill of 890 dead links in 167 of 704 PDFs), bob-cli-10g/10h/10i, bob-cli-zb (docs budgets). This landing: intake skip-untracked so carried files and the write-once store join the ingest commit; apply_gate on every render; vault-path classification; hidden-path warnings; overwrite dry-run JSON; docs order. just check passed; just docs-check passed. epic-symbols bob-cli-10a is clear. No ancestor. No force.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10a.1](bob-cli-10a.1.md) | obsidian://bob-ref handler in bob-navigation-hotkeys | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.2](bob-cli-10a.2.md) | Render-time link ladder for vault paths and plain-text fallbacks | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.3](bob-cli-10a.3.md) | Post-render link gate on every bob-rendered PDF | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.4](bob-cli-10a.4.md) | Carry linked files into \_generated/ref-files | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.5](bob-cli-10a.5.md) | Bake obsidian://bob-ref links for references | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.6](bob-cli-10a.6.md) | Link audit row in bob ref doctor | ✓ closed | small | 2026-12-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10a: Links in bob-rendered PDFs land or print as text [closed]"]
    n1["bob-cli-10a.1: obsidian://bob-ref handler in bob-navigation-hotkeys [closed]"]
    n2["bob-cli-10a.2: Render-time link ladder for vault paths and plain-text fallbacks [closed]"]
    n3["bob-cli-10a.3: Post-render link gate on every bob-rendered PDF [closed]"]
    n4["bob-cli-10a.4: Carry linked files into _generated/ref-files [closed]"]
    n5["bob-cli-10a.5: Bake obsidian://bob-ref links for references [closed]"]
    n6["bob-cli-10a.6: Link audit row in bob ref doctor [closed]"]
    n7["bob-cli-10a.7: Finish links in bob-rendered PDFs — bob-ref handler contract and link-gate, ladder, carry, and audit fixes [closed]"]
    n8["bob-cli-10a.7.1: bob-ref protocol handler honors its contract (bob-plugins) [closed]"]
    n9["bob-cli-10a.7.2: Link gate keeps working links and covers every bob-rendered route [closed]"]
    n10["bob-cli-10a.7.3: Ladder and carry correctness and their missing tests [closed]"]
    n11["bob-cli-10a.7.4: Live doctor link audit, audit tests, measured backfill proposal, and docs links [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n7 --> n11
    n1 -.-> n5
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
    n8 -.-> n11
    n9 -.-> n10
    n9 -.-> n11
    n10 -.-> n11
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.1/README.md) | [bob-cli-10a.1](bob-cli-10a.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.2.md) | [bob-cli-10a.2](bob-cli-10a.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.3/README.md) | [bob-cli-10a.3](bob-cli-10a.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.4/README.md) | [bob-cli-10a.4](bob-cli-10a.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.5/README.md) | [bob-cli-10a.5](bob-cli-10a.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.6/README.md) | [bob-cli-10a.6](bob-cli-10a.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.1/README.md) | [bob-cli-10a.7.1](bob-cli-10a.7.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.7.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.2/README.md) | [bob-cli-10a.7.2](bob-cli-10a.7.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.3/README.md) | [bob-cli-10a.7.3](bob-cli-10a.7.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.4.md) | [bob-cli-10a.7.4](bob-cli-10a.7.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md) | [bob-cli-10a.7](bob-cli-10a.7.md) | 3 |
| [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md) | [bob-cli-10a](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@62d37d5`](https://github.com/bobs-org/bob-plugins/commit/62d37d52ffa8ca64e14477fa78d0b11420c00e8c) | feat(refs): add bob-ref PDF protocol handler | [bob-cli-10a.1](bob-cli-10a.1.md) | 2026-12-16 16:15:10 EST |
| bob-cli | [`20636e2`](https://github.com/bobs-org/bob-cli/commit/20636e2c9837cb31d1111e31d2d4151246481a96) | feat(highlights): land local file links in bob-rendered PDFs | [bob-cli-10a.2](bob-cli-10a.2.md) | 2026-12-16 19:39:42 EST |
| bob-cli | [`d3c35da`](https://github.com/bobs-org/bob-cli/commit/d3c35da9abf581ba7c4b5d35169686d970446e1e) | feat(highlights): post-render link gate on every bob-rendered PDF | [bob-cli-10a.3](bob-cli-10a.3.md) | 2026-12-16 22:07:51 EST |
| bob-cli | [`fce3c56`](https://github.com/bobs-org/bob-cli/commit/fce3c56bfdc7f0f0aa2142070b12181c3a2e8b0a) | feat(highlights): carry linked files into reference storage | [bob-cli-10a.4](bob-cli-10a.4.md) | 2026-12-16 23:02:43 EST |
| bob-cli | [`cf97d27`](https://github.com/bobs-org/bob-cli/commit/cf97d27573a7a905d59bd046afc2eb0fda10c6d9) | feat(highlights): add bob-rendered PDF link audit row to bob ref doctor | [bob-cli-10a.6](bob-cli-10a.6.md) | 2026-12-16 23:04:25 EST |
| bob-cli | [`78f810d`](https://github.com/bobs-org/bob-cli/commit/78f810dc2d10ab88a365203dce37fffc5fe45f4e) | feat(highlights): bake obsidian://bob-ref links for references | [bob-cli-10a.5](bob-cli-10a.5.md) | 2026-12-16 23:47:21 EST |
| bob-cli | [`39a923f`](https://github.com/bobs-org/bob-cli/commit/39a923f37d9ce7dff9620e918c2e77d80bc5531e) | fix(highlights): clear clippy-gate errors in local-links carry | [bob-cli-10a](README.md) | 2026-12-17 00:35:06 EST |
| bob-plugins | [`bob-plugins@334b6dd`](https://github.com/bobs-org/bob-plugins/commit/334b6dde1e11867c1bd48d09a1a0fc36a13972ae) | fix(navigation): honor bob-ref URI contract | [bob-cli-10a.7.1](bob-cli-10a.7.1.md) | 2026-12-17 01:05:31 EST |
| bob-cli | [`d470fed`](https://github.com/bobs-org/bob-cli/commit/d470fed8dd3bee2b05ea7a10c618e49a7fc13c4c) | fix(highlights): keep working PDF links and gate every bob-rendered route | [bob-cli-10a.7.2](bob-cli-10a.7.2.md) | 2026-12-17 01:38:16 EST |
| bob-cli | [`ccb5f6d`](https://github.com/bobs-org/bob-cli/commit/ccb5f6d1d24727decf97b06f2cf3f06fb69b33ec) | fix(highlights-ref): close ladder and carry correctness gaps | [bob-cli-10a.7.3](bob-cli-10a.7.3.md) | 2026-12-17 02:43:56 EST |
| bob-cli | [`a680456`](https://github.com/bobs-org/bob-cli/commit/a680456ef8e537064363ea3cf3f278c5950ea008) | fix(highlights-ref): reclassify vault-dependent doctor PDF links live | [bob-cli-10a.7.4](bob-cli-10a.7.4.md) | 2026-12-17 04:20:13 EST |
| bob-cli | [`cfd8810`](https://github.com/bobs-org/bob-cli/commit/cfd8810bc51c83b57d05e9c1e6bccf6d81c5e9f2) | refactor(highlights): remove the reintroduced unused link preview wrapper | [bob-cli-10a.7](bob-cli-10a.7.md) | 2026-12-17 04:44:48 EST |
| bob-cli | [`80b66db`](https://github.com/bobs-org/bob-cli/commit/80b66db86477d5be4d04a1269ef76f6054882052) | fix(highlights): keep carried files in the ingest commit | [bob-cli-10a.7](bob-cli-10a.7.md) | 2026-12-17 06:28:34 EST |
| bob-cli--plans | [`bob-cli--plans@e192f01`](https://github.com/bobs-org/bob-cli--plans/commit/e192f0173dc8cccb65ed38333292b9bbd9abc32d) | docs(plans): mark the ref PDF link epics done | [bob-cli-10a.7](bob-cli-10a.7.md) | 2026-12-17 06:29:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.land][1] | Protocol-registration test failures trace to bob-cli-10a.1 commit 62d37d52; confirm epic scope before recording a DISCOVERED ISSUE | 2 |
| read-by | [agent:bob-cli-105.land][2] | Check whether the highlights epic already knows its clippy gate errors and the bob-ref protocol test failures | 1 |
| read-by | [agent:bob-cli-10a.3][3] | Need epic scope for phase 10a.3 | 1 |
| read-by | [agent:bob-cli-10a.6][4] | need epic status and phase list | 1 |
| read-by | [agent:bob-cli-10a.7.land][5] | Need the original plan and previous landing findings for child verification | 1 |
| read-by | [agent:bob-cli-10a.land][6] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-104.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md

<!-- sase:referenced-by:end -->
