# Bead: bob-cli-vf — Highlights ⌘S scans only the saved PDF

[Bead Pages](../README.md) / bob-cli-vf

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8a.plan.md) · **Assignee:** `bob-cli-vf.land`
**Created:** 2026-12-06 21:42:35 EST
**Plan:** [202612/highlights\_cmd\_s\_scoped\_ref\_scan.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/highlights_cmd_s_scoped_ref_scan.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md

<!-- sase:links:end -->

## Description

Saving a library PDF in Highlights syncs just that PDF in about a second without freezing Highlights or forcing a reload of the open tab, and every remaining full bob ref scan stops rebuilding the whole-vault parent list per archived PDF.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vf.1](bob-cli-vf.1.md) | Resolve reading-task parents lazily, once per scan | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-vf.2](bob-cli-vf.2.md) | Add a repeatable PDF selector to bob ref scan | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vf.3](bob-cli-vf.3.md) | Scope the Highlights ⌘S scan to the saved PDF in Bob Mac Capture | ◐ in_progress | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vf: Highlights ⌘S scans only the saved PDF [in_progress]"]
    n1["bob-cli-vf.1: Resolve reading-task parents lazily, once per scan [closed]"]
    n2["bob-cli-vf.2: Add a repeatable PDF selector to bob ref scan [closed]"]
    n3["bob-cli-vf.3: Scope the Highlights ⌘S scan to the saved PDF in Bob Mac Capture [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vf.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.1/README.md) | [bob-cli-vf.1](bob-cli-vf.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-vf.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.2/README.md) | [bob-cli-vf.2](bob-cli-vf.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-vf.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vf.3.md) | [bob-cli-vf.3](bob-cli-vf.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-vf.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.land/README.md) | [bob-cli-vf](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e275350`](https://github.com/bobs-org/bob-cli/commit/e2753506169f2cede530e19dc1c2b1a4c6aaaad1) | feat(ref): add repeatable -p/--pdf selector to bob ref scan | [bob-cli-vf.2](bob-cli-vf.2.md) | 2026-12-07 06:09:25 EST |
| bob-mac-capture | [`bob-mac-capture@5cdf149`](https://github.com/bobs-org/bob-mac-capture/commit/5cdf14906decf583bc3c9837dd0c1b52bc069ce8) | feat(mac-capture): scope Highlights Cmd-S scan to the saved PDF | [bob-cli-vf.3](bob-cli-vf.3.md) | 2026-12-07 07:01:00 EST |
