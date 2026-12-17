# Bead: bob-cli-10k — Open the producing agent from a Bob reference and its PDF

[Bead Pages](../README.md) / bob-cli-10k

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.land`
**Created:** 2026-12-17 10:21:29 EST · **Closed:** 2026-12-17 18:21:53 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_agent_sidecar_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md

<!-- sase:links:end -->

## Description

One click in Obsidian or Highlights opens the synthesis agent's hosted page, with a readable name when no page exists.

## Notes

[2026-12-17T22:50:30Z · bob-cli-10k.land] Follow-up triage (all 6 PROPOSED FOLLOW-UP child notes):
1) bob-cli-10k.2 note #3 (cold sase agent url lookup latency 2.58–3.59s racing 3s hook timeout): filed bob-cli-10p (bug, medium, ready).
2) bob-cli-10k.4 note #1a (bob-plugins test-prose-field-roles took-card-modal bob-text assertion): declined — already tracked on bob-cli-109 note #2, fixed in bob-plugins 92f3a5e8 (bob-cli-109.5.1.5), resolved in bob-cli-109 note #3, and verified 3/3 passing on bob-plugins HEAD e9160232.
3) bob-cli-10k.4 note #1b (bob-plugins test-ledger-tools-task-tags cargo run ETIMEDOUT): corroborated semantic duplicate bob-cli-10f via sase bead +1.
4) bob-cli-10k.7 note #1 (bob ref reparent 60s busy loop on synthetic mac_inbox.md): filed bob-cli-10m (bug, small, ready).
5) bob-cli-10k.7 note #2 (source_store::write_for_create_reporting hardcodes 60s lock wait ignoring BOB_REF_INTAKE_LOCK_WAIT_SECONDS): filed bob-cli-10n (bug, small, ready).
6) bob-cli-10k.7 note #3 (native::capture::took::assemble::tests::settled_day_survives_production_reconcile_twice flakes on unisolated maintenance.lock): attached DISCOVERED ISSUE note to causally related active epic bob-cli-109 (introduced by 81fe1996 for bob-cli-109.1.1); no task created.
7) bob-cli-10k.8 note #3 (bob-mac-capture macOS CI failures in CaptureHashAliasTests/testItemStartBackslashPreservesSeparatedTitleSuffix and CaptureTypeExpansionHostedTests/testSeparatedSuffixBackspaceRestoresParkedMarkerCaret): filed bob-cli-10o (ci, large, ready).

[2026-12-17T23:09:55Z · bob-cli-10k.land] LAND AUDIT (bob-cli-10k.land, bob-cli HEAD b9bcc029): Verified all 8 closed phases, source code, commits (bob-cli 8b9c7ede/63aef12f/81c03362/7fc57ce0, sase 108bd4a106, bob-plugins 36cff790, chezmoi 3e4c193f, bob-mac-capture 9362f2b9), DECISIONS (capture_cli=lower_strict, pdf_credit=pill, mac_refs=yes, history=prospective, delegation=separate), zero NO COMMIT child notes, clean epic-symbols, and post-start integration across all 5 repos (no conflicts). Verification: just check passed fmt/clippy and 16,519/16,520 tests (sole failure: unrelated completion::vault::deadline_override_keeps_working 150ms fallback flake, passed 3/3 isolated, corroborated on active epic bob-cli-3j); just docs-check passed all gates; ref_agent_acceptance --with-checkouts passed 5/5 (0 skipped); bob-plugins build:check/docs:check/ref-note-card tests passed; bob-mac-capture check-scripts passed; chezmoi bob_research_capture_test.sh passed 17/17. Proposing tier:tale landing plan (sase_plan_ref_agent_landing.md, size:small) for the two remaining epic-caused gaps — (1) bob-plugins Ref Card narrow middle elision (text-overflow:ellipsis on inline-flex + hover on name-only span) and (2) chezmoi capture hook help probe/URL validation/§6 bashunit test matrix — followed by bob-cli-10k closeout.

[2026-12-17T23:21:53Z · bob-cli-10k.land] Verified all 8 phases across bob-cli, sase, bob-plugins, chezmoi, and bob-mac-capture; fixed bob-plugins Ref Card narrow middle elision (bob-cli-10k.4) with build/build:check/ref-note-card 20/20/docs:check/plugins sync passing; tightened chezmoi capture hook help probe, URL validation, sibling matching, and 24-test bashunit suite (bob-cli-10k.6) with just test-bash passing; verified ref_agent_acceptance --with-checkouts 5/5 (0 skipped); triaged follow-ups bob-cli-10m/10n/10o/10p + bob-cli-10f + bob-cli-109.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10k.1](bob-cli-10k.1.md) | Preserve the producer pair through sync and expose it to readers | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.2](bob-cli-10k.2.md) | Resolve hosted agent pages in SASE and export them to hooks | ✓ closed | medium | 2026-12-17 | 1 | 0 |
| [bob-cli-10k.3](bob-cli-10k.3.md) | Carry the effective producer through every reference creation route | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.4](bob-cli-10k.4.md) | Make the producer a readable, accessible Ref Card byline | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.5](bob-cli-10k.5.md) | Render the page-one credit and preserve authored link positions | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.6](bob-cli-10k.6.md) | Credit the synthesis lead when the research hook publishes a report | ✓ closed | small | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.7](bob-cli-10k.7.md) | Verify publication through capture and both reading surfaces | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [bob-cli-10k.8](bob-cli-10k.8.md) | Finish the Bob Refs compatibility check and optional Mac interface | ✓ closed | medium | 2026-12-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10k: Open the producing agent from a Bob reference and its PDF [closed]"]
    n1["bob-cli-10k.1: Preserve the producer pair through sync and expose it to readers [closed]"]
    n2["bob-cli-10k.2: Resolve hosted agent pages in SASE and export them to hooks [closed]"]
    n3["bob-cli-10k.3: Carry the effective producer through every reference creation route [closed]"]
    n4["bob-cli-10k.4: Make the producer a readable, accessible Ref Card byline [closed]"]
    n5["bob-cli-10k.5: Render the page-one credit and preserve authored link positions [closed]"]
    n6["bob-cli-10k.6: Credit the synthesis lead when the research hook publishes a report [closed]"]
    n7["bob-cli-10k.7: Verify publication through capture and both reading surfaces [closed]"]
    n8["bob-cli-10k.8: Finish the Bob Refs compatibility check and optional Mac interface [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n6
    n3 -.-> n5
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.1/README.md) | [bob-cli-10k.1](bob-cli-10k.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.2/README.md) | [bob-cli-10k.2](bob-cli-10k.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-10k.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.3.md) | [bob-cli-10k.3](bob-cli-10k.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.4/README.md) | [bob-cli-10k.4](bob-cli-10k.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.5/README.md) | [bob-cli-10k.5](bob-cli-10k.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.6/README.md) | [bob-cli-10k.6](bob-cli-10k.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md) | [bob-cli-10k.7](bob-cli-10k.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.8.md) | [bob-cli-10k.8](bob-cli-10k.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-10k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.land.md) | [bob-cli-10k](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8b9c7ed`](https://github.com/bobs-org/bob-cli/commit/8b9c7ede7a736718d691c07db848b9cb966f42b3) | feat(refs): sync producer attribution and expose it in reads | [bob-cli-10k.1](bob-cli-10k.1.md) | 2026-12-17 11:23:09 EST |
| bob-plugins | [`bob-plugins@36cff79`](https://github.com/bobs-org/bob-plugins/commit/36cff7906f581327a2afcb8dd178ec3933294c74) | feat(ref-card): render producer as readable accessible byline | [bob-cli-10k.4](bob-cli-10k.4.md) | 2026-12-17 11:56:10 EST |
| bob-cli | [`63aef12`](https://github.com/bobs-org/bob-cli/commit/63aef12f4636075e76aa03874930d13896213c21) | feat(ref): credit synthesis agents on bob ref create | [bob-cli-10k.3](bob-cli-10k.3.md) | 2026-12-17 13:43:07 EST |
| bob-cli | [`81c0336`](https://github.com/bobs-org/bob-cli/commit/81c03362722be26304e5b2f04d50ca292b8df957) | feat(highlights): render linked page-one agent credits | [bob-cli-10k.5](bob-cli-10k.5.md) | 2026-12-17 15:05:43 EST |
| chezmoi | [`chezmoi@3e4c193`](https://github.com/bbugyi200/dotfiles/commit/3e4c193f8eae3968dadcbf084aa58b9cddb14552) | feat(capture): credit synthesis lead in research hook | [bob-cli-10k.6](bob-cli-10k.6.md) | 2026-12-17 15:13:55 EST |
| bob-cli | [`7fc57ce`](https://github.com/bobs-org/bob-cli/commit/7fc57ce0a903671cba7d60e9c16ea091c852e85e) | test(ref): add producer attribution acceptance harness and docs | [bob-cli-10k.7](bob-cli-10k.7.md) | 2026-12-17 16:15:50 EST |
| bob-mac-capture | [`bob-mac-capture@9362f2b`](https://github.com/bobs-org/bob-mac-capture/commit/9362f2b9a7e83126df7638dd76257a66a1902f44) | feat(refs): surface synthesis-agent attribution from bob ref list | [bob-cli-10k.8](bob-cli-10k.8.md) | 2026-12-17 16:46:26 EST |
| bob-plugins | [`bob-plugins@e2a882f`](https://github.com/bobs-org/bob-plugins/commit/e2a882f184cdc3d145c5a87313a117708ce07975) | fix(bob-ledger-tools): middle-elide Ref Card agent byline on narrow cards | [bob-cli-10k](README.md) | 2026-12-17 18:22:41 EST |
| chezmoi | [`chezmoi@3301232`](https://github.com/bbugyi200/dotfiles/commit/330123250fc8393ab35eb84a2a7df89c260b9a8d) | fix(bob-research-capture): tighten help probe, URL validation, and bashunit tests | [bob-cli-10k](README.md) | 2026-12-17 18:23:31 EST |
| bob-cli--plans | [`bob-cli--plans@e7490a4`](https://github.com/bobs-org/bob-cli--plans/commit/e7490a4cf93ab9289b3d384373ddc38c7e6ed004) | docs(plans): mark ref\_agent\_sidecar\_links epic plan done | [bob-cli-10k](README.md) | 2026-12-17 18:24:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.7][1] | Check parent epic and sibling phase status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->
