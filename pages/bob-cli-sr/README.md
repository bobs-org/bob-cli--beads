# Bead: bob-cli-sr — Line-owned %c: the clipboard lands where you type it

[Bead Pages](../README.md) / bob-cli-sr

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.land`
**Created:** 2026-12-01 12:12:52 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_clip_line_owned.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md

<!-- sase:links:end -->

## Description

`%c` files the clipboard beneath the line it is typed on, on every line that writes a block, so the screenshot draft (`@bob+gap-time` / `- [ ] Fix issue %c`) and every other note-bearing context just works. Every line that writes nothing refuses honestly and identically in the `%` menu, `capture-parse`, the dry-run preview, and the commit. Bob sends exact preview rows so Bob Mac Capture shows each clip, tinted, exactly where it will land.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sr.1](bob-cli-sr.1.md) | One clip placement resolver behind every surface | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.10](bob-cli-sr.10.md) | Clips in record notes | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.11](bob-cli-sr.11.md) | The clip you previewed is the clip you capture | ◐ in_progress | small | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.12](bob-cli-sr.12.md) | Every clip names its destination | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.13](bob-cli-sr.13.md) | Bob Mac Capture clip targets, grouped cards, and clip\_changed | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.14](bob-cli-sr.14.md) | Record the line-owned clip rule in memory | ◐ in_progress | small | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.2](bob-cli-sr.2.md) | Fix the live %c data-loss and notebook defects | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.3](bob-cli-sr.3.md) | Exact preview rows on the capture JSON wire | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.4](bob-cli-sr.4.md) | Bob Mac Capture renders Bob's preview rows and refusals once | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.5](bob-cli-sr.5.md) | Grammar 41: %c becomes line-owned | ◐ in_progress | large | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.6](bob-cli-sr.6.md) | Clips on existing tasks, links, and fan-out | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.7](bob-cli-sr.7.md) | Clips throughout notebooks | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.8](bob-cli-sr.8.md) | Clips in project-note rows, section lists, and Pomodoro notes | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.9](bob-cli-sr.9.md) | Clips in Pomodoro-close and past Work Logs | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sr: Line-owned %c: the clipboard lands where you type it [in_progress]"]
    n1["bob-cli-sr.1: One clip placement resolver behind every surface [closed]"]
    n2["bob-cli-sr.10: Clips in record notes [in_progress]"]
    n3["bob-cli-sr.11: The clip you previewed is the clip you capture [in_progress]"]
    n4["bob-cli-sr.12: Every clip names its destination [in_progress]"]
    n5["bob-cli-sr.13: Bob Mac Capture clip targets, grouped cards, and clip_changed [in_progress]"]
    n6["bob-cli-sr.14: Record the line-owned clip rule in memory [in_progress]"]
    n7["bob-cli-sr.2: Fix the live %c data-loss and notebook defects [closed]"]
    n8["bob-cli-sr.3: Exact preview rows on the capture JSON wire [in_progress]"]
    n9["bob-cli-sr.4: Bob Mac Capture renders Bob's preview rows and refusals once [in_progress]"]
    n10["bob-cli-sr.5: Grammar 41: %c becomes line-owned [in_progress]"]
    n11["bob-cli-sr.6: Clips on existing tasks, links, and fan-out [in_progress]"]
    n12["bob-cli-sr.7: Clips throughout notebooks [in_progress]"]
    n13["bob-cli-sr.8: Clips in project-note rows, section lists, and Pomodoro notes [in_progress]"]
    n14["bob-cli-sr.9: Clips in Pomodoro-close and past Work Logs [in_progress]"]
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
    n1 -.-> n8
    n1 -.-> n10
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
    n7 -.-> n10
    n8 -.-> n9
    n8 -.-> n10
    n9 -.-> n5
    n10 -.-> n2
    n10 -.-> n3
    n10 -.-> n11
    n10 -.-> n12
    n10 -.-> n13
    n10 -.-> n14
    n11 -.-> n4
    n11 -.-> n6
    n12 -.-> n4
    n13 -.-> n4
    n13 -.-> n6
    n14 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.1/README.md) | [bob-cli-sr.1](bob-cli-sr.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.10/README.md) | [bob-cli-sr.10](bob-cli-sr.10.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.11/README.md) | [bob-cli-sr.11](bob-cli-sr.11.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.12/README.md) | [bob-cli-sr.12](bob-cli-sr.12.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.13/README.md) | [bob-cli-sr.13](bob-cli-sr.13.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.14/README.md) | [bob-cli-sr.14](bob-cli-sr.14.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.2/README.md) | [bob-cli-sr.2](bob-cli-sr.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.3/README.md) | [bob-cli-sr.3](bob-cli-sr.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.4/README.md) | [bob-cli-sr.4](bob-cli-sr.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5/README.md) | [bob-cli-sr.5](bob-cli-sr.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.6/README.md) | [bob-cli-sr.6](bob-cli-sr.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.7/README.md) | [bob-cli-sr.7](bob-cli-sr.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.8/README.md) | [bob-cli-sr.8](bob-cli-sr.8.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.9/README.md) | [bob-cli-sr.9](bob-cli-sr.9.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.land/README.md) | [bob-cli-sr](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c72086c`](https://github.com/bobs-org/bob-cli/commit/c72086cbce061abf2a9089a5e2a685f473be38df) | fix(capture): nest same-line req clips and repair notebook clip wrappers | [bob-cli-sr.2](bob-cli-sr.2.md) | 2026-12-01 12:47:57 EST |
| bob-cli | [`a1668b1`](https://github.com/bobs-org/bob-cli/commit/a1668b17c02b1a48caaea64ed712c1c8cd119c9b) | feat(capture): one clip placement resolver behind every surface | [bob-cli-sr.1](bob-cli-sr.1.md) | 2026-12-01 12:59:49 EST |
