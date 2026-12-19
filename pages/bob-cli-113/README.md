# Bead: bob-cli-113 — YouTube Video References (ref\_type videos)

[Bead Pages](../README.md) / bob-cli-113

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.land`
**Created:** 2026-12-19 06:52:24 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/youtube_ref_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md

<!-- sase:links:end -->

## Description

Support YouTube single-video links as first-class, PDF-backed ref_type: videos dossiers across bob-cli, Google Keep sync, Obsidian Ref Card / Reading Board, Bob Mac Capture / Bob Refs, and migrate the two 2026-12-18 Keep video shares.

## Notes

[2026-12-19T14:47:29Z · bob-cli-112.land] DISCOVERED ISSUE: Triaged from bob-cli-112.4 (note #2): src/native/config/mod.rs:433 (BOB_YOUTUBE_API_KEY, landed in e4d35479 for bob-cli-113.1) causes bob-docs lint and tools/docs/tests/test_lint.py (test_real_site_passes_lint, test_contract_grammar_examples_survive) to fail until documented or excepted (e.g., in bob-cli-113.3).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-113.1](bob-cli-113.1.md) | YouTube URL grammar, policy, identity, and capture lane | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-113.2](bob-cli-113.2.md) | Bot-gate-resilient metadata ladder, PDF dossiers, and video.json store | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-113.3](bob-cli-113.3.md) | Ref create, background ingest, Google Keep verification, and docs | ◐ in_progress | medium | 2026-12-19 | 1 | 0 |
| [bob-cli-113.4](bob-cli-113.4.md) | Obsidian videos Ref Card, Reading Board, and Copy Moment modal | ◐ in_progress | medium | 2026-12-19 | 1 | 0 |
| [bob-cli-113.5](bob-cli-113.5.md) | Bob Mac Capture preview fix and Bob Refs video support | ◐ in_progress | medium | 2026-12-19 | 1 | 0 |
| [bob-cli-113.6](bob-cli-113.6.md) | Update refs.base and migrate the two 2026-12-18 Keep video shares | ◐ in_progress | small | 2026-12-19 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-113: YouTube Video References (ref_type videos) [in_progress]"]
    n1["bob-cli-113.1: YouTube URL grammar, policy, identity, and capture lane [closed]"]
    n2["bob-cli-113.2: Bot-gate-resilient metadata ladder, PDF dossiers, and video.json store [closed]"]
    n3["bob-cli-113.3: Ref create, background ingest, Google Keep verification, and docs [in_progress]"]
    n4["bob-cli-113.4: Obsidian videos Ref Card, Reading Board, and Copy Moment modal [in_progress]"]
    n5["bob-cli-113.5: Bob Mac Capture preview fix and Bob Refs video support [in_progress]"]
    n6["bob-cli-113.6: Update refs.base and migrate the two 2026-12-18 Keep video shares [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.1/README.md) | [bob-cli-113.1](bob-cli-113.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-113.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.2/README.md) | [bob-cli-113.2](bob-cli-113.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-113.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md) | [bob-cli-113.3](bob-cli-113.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-113.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.4/README.md) | [bob-cli-113.4](bob-cli-113.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-113.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.5/README.md) | [bob-cli-113.5](bob-cli-113.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-113.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.6/README.md) | [bob-cli-113.6](bob-cli-113.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-113.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.land/README.md) | [bob-cli-113](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e4d3547`](https://github.com/bobs-org/bob-cli/commit/e4d354796b38b175083ace460d6aaa037811611f) | feat!: add YouTube URL identity and capture routing | [bob-cli-113.1](bob-cli-113.1.md) | 2026-12-19 08:38:07 EST |
| bob-cli | [`ae07da5`](https://github.com/bobs-org/bob-cli/commit/ae07da57b8cc55ef2c62b17c357792d6b51b2c6a) | feat(youtube): bot-gate-resilient metadata ladder, PDF dossiers, and video.json store | [bob-cli-113.2](bob-cli-113.2.md) | 2026-12-19 10:33:38 EST |
