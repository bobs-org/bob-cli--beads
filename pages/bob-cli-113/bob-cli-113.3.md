# Bead: bob-cli-113.3 — Ref create, background ingest, Google Keep verification, and docs

[Bead Pages](../README.md) / [bob-cli-113](README.md) / bob-cli-113.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.3` · **Size:** medium
**Created:** 2026-12-19 06:52:25 EST · **Closed:** 2026-12-19 14:36:06 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

## Description

youtube-create-ingest-gkeep: wire bob ref create, ingest_url, Keep titled-video oEmbed verification and repeat timestamps, CLI help, and reference documentation.

## Notes

[2026-12-19T19:35:37Z · bob-cli-113.3] PROPOSED FOLLOW-UP: Add completion::kinds decisions for agents requests:expect and agents requests:image-index — clean-base commit 10006588 (SASE_BEAD sase-20v.1.1) added those flags without completion kinds entries, causing lib test native::completion::kinds::tests::every_value_arg_has_a_decision to fail identically on clean base.

[2026-12-19T19:35:48Z · bob-cli-113.3] PROPOSED FOLLOW-UP: Fix pre-existing bob-docs lint nav error on mounted docs/reference/plugins/bob-snippets.md — missing from bob-plugins nav.yml, tracked by active phase bob-cli-114.5.

[2026-12-19T19:36:06Z · bob-cli-113.3] Completed Phase 3 youtube-create-ingest-gkeep (bob ref create YouTube route + overwrite/birth lineage video_rel & youtube: parity, ingest_url Video route, gkeep titled-video oEmbed verification & repeat ?t= file_task handling, CLI help, and reference docs). Verified after final edit: sase tool run check 122b7f13bff6d7836bbdd68ff98b001d passed cargo fmt --check, strict cargo clippy --workspace --all-targets --all-features, cli (5280/5280), gkeep_list (25/25), gkeep_pull (60/60), gcal_*, gmail_*, and all other integration/doctest binaries; --lib passed 10436/10437 with only pre-existing clean-base failure native::completion::kinds::tests::every_value_arg_has_a_decision (agents requests:expect, agents requests:image-index from 10006588). Verified just check-adapter, just check-web-clip-adapter, just check-release-tools (128/128), all just check-scripts checks (incl. BOB_BIN highlights_coordination_acceptance 13/13 & ref_agent_acceptance 5/5, install_ui 152/152), and docs gates (gen --check, build, links 0 errors, urls 297 pages, search smoke 146 cases, tutorial, media --check, all 31 offline docs pytest suites); bob-docs lint failed only on pre-existing bob-snippets.md nav issue tracked by bob-cli-114.5. Both clean-base failures recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [bob-cli-113.2](bob-cli-113.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-113.4](bob-cli-113.4.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-113.5](bob-cli-113.5.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md) | [bob-cli-113.3](bob-cli-113.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b6e0dd7`](https://github.com/bobs-org/bob-cli/commit/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce) | feat!: add YouTube ref create, ingest, gkeep verification, and docs | [bob-cli-113.3](bob-cli-113.3.md) | 2026-12-19 14:37:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-112.4][1] | Check whether bob-cli-113.3 already plans BOB_YOUTUBE_API_KEY configuration docs | 2 |
| read-by | [agent:bob-cli-113.3][2] | Verify current bead notes and scope | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md

<!-- sase:referenced-by:end -->
