# Bead: bob-cli-sm — A start you did not size fits before the next event

[Bead Pages](../README.md) / bob-cli-sm

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ii](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ii.md) · **Assignee:** `bob-cli-sm.land`
**Created:** 2026-12-01 09:55:55 EST
**Plan:** [202612/bare\_start\_fits\_before\_next\_event.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bare_start_fits_before_next_event.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bare_start_fits_before_next_event.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bare_start_fits_before_next_event.md

<!-- sase:links:end -->

## Description

A bare `=` (any Pomodoro start whose length was not typed) ends at the next open Event Task instead of running into it, and every client says so with a calm notice naming the cut and the `=5` escape, across bob-cli, Bob Mac Capture, and Obsidian `se<X>` + Tab.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sm.1](bob-cli-sm.1.md) | Default-fit rule, JSON contract, vectors, and docs in bob-cli | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sm.2](bob-cli-sm.2.md) | Calm fit banner and deduplicated warnings in Bob Mac Capture | ◐ in_progress | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sm.3](bob-cli-sm.3.md) | Mirror the default fit in Obsidian se\<X\> + Tab | ✓ closed | medium | 2026-12-01 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sm: A start you did not size fits before the next event [in_progress]"]
    n1["bob-cli-sm.1: Default-fit rule, JSON contract, vectors, and docs in bob-cli [closed]"]
    n2["bob-cli-sm.2: Calm fit banner and deduplicated warnings in Bob Mac Capture [in_progress]"]
    n3["bob-cli-sm.3: Mirror the default fit in Obsidian se&lt;X&gt; + Tab [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sm.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.1/README.md) | [bob-cli-sm.1](bob-cli-sm.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sm.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sm.2.md) | [bob-cli-sm.2](bob-cli-sm.2.md) | 1 |
| [bbugyi200.athena.bob-cli-sm.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.3/README.md) | [bob-cli-sm.3](bob-cli-sm.3.md) | 0 |
| [bbugyi200.athena.bob-cli-sm.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.land/README.md) | [bob-cli-sm](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c0f1db2`](https://github.com/bobs-org/bob-cli/commit/c0f1db2aeff1bedad2b0754dd607fd7822201ed0) | feat(capture)!: fit default-length Pomodoros before events | [bob-cli-sm.1](bob-cli-sm.1.md) | 2026-12-01 10:47:39 EST |
| bob-mac-capture | [`bob-mac-capture@e87ff0f`](https://github.com/bobs-org/bob-mac-capture/commit/e87ff0f1711c85848c1cacc6f2b717de4add884c) | feat(capture): fit default-length starts before the next event in Mac panel | [bob-cli-sm.2](bob-cli-sm.2.md) | 2026-12-01 11:12:24 EST |
