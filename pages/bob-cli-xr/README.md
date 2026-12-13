# Bead: bob-cli-xr — Name the exact bob and Mac Capture build in the capture panel

[Bead Pages](../README.md) / bob-cli-xr

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.97.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.97.plan.md) · **Assignee:** `bob-cli-xr.land`
**Created:** 2026-12-13 15:54:41 EST
**Plan:** [202612/version\_identity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/version_identity.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md

<!-- sase:links:end -->

## Description

The capture panel shows the bullet-b glyph plus the exact bob-cli and bob-mac-capture builds that are running, and every clean installed build of either program has a version string that names its commit, without touching release-train version numbers.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-xr.1](bob-cli-xr.1.md) | Teach bob-host-currency to read commit-stamped versions | ✓ closed | small | 2026-12-13 | 1 | 1 |
| [bob-cli-xr.2](bob-cli-xr.2.md) | Stamp bob --version with the built commit | ◐ in_progress | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xr.3](bob-cli-xr.3.md) | Stamp the Mac app bundle with its commit | ✓ closed | small | 2026-12-13 | 1 | 0 |
| [bob-cli-xr.4](bob-cli-xr.4.md) | Redesign the capture-panel title | ◐ in_progress | medium | 2026-12-13 | 1 | 0 |
| [bob-cli-xr.5](bob-cli-xr.5.md) | Show and copy both versions in Settings | ◐ in_progress | small | 2026-12-13 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xr: Name the exact bob and Mac Capture build in the capture panel [in_progress]"]
    n1["bob-cli-xr.1: Teach bob-host-currency to read commit-stamped versions [closed]"]
    n2["bob-cli-xr.2: Stamp bob --version with the built commit [in_progress]"]
    n3["bob-cli-xr.3: Stamp the Mac app bundle with its commit [closed]"]
    n4["bob-cli-xr.4: Redesign the capture-panel title [in_progress]"]
    n5["bob-cli-xr.5: Show and copy both versions in Settings [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-xr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.1/README.md) | [bob-cli-xr.1](bob-cli-xr.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-xr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.2.md) | [bob-cli-xr.2](bob-cli-xr.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-xr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.3.md) | [bob-cli-xr.3](bob-cli-xr.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-xr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.4/README.md) | [bob-cli-xr.4](bob-cli-xr.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-xr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.5/README.md) | [bob-cli-xr.5](bob-cli-xr.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-xr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.land/README.md) | [bob-cli-xr](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`290939f`](https://github.com/bobs-org/bob-cli/commit/290939f0f71f1a2cfdbb53dd3c73e86a6881962d) | feat(dev): add bob-host-currency with commit-ancestry version checks | [bob-cli-xr.1](bob-cli-xr.1.md) | 2026-12-13 16:10:31 EST |
| bob-cli | [`8252092`](https://github.com/bobs-org/bob-cli/commit/82520925f3a2f3b582f840575833a8adc3063a9f) | feat(cli): name the built commit in bob --version | [bob-cli-xr.2](bob-cli-xr.2.md) | 2026-12-13 17:32:36 EST |
