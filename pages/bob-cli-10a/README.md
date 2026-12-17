# Bead: bob-cli-10a — Links in bob-rendered PDFs land or print as text

[Bead Pages](../README.md) / bob-cli-10a

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.land`
**Created:** 2026-12-16 16:03:04 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_pdf_local_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md

<!-- sase:links:end -->

## Description

Every clickable link in a PDF that bob renders opens something useful (a vault file, a reference's PDF, a carried copy, or a web URL), anything bob cannot make open prints as plain text with a create-time warning, and bob ref doctor reports the dead links still in the existing library.

## Notes

[2026-12-17T00:31:17Z · bob-cli-104.land] DISCOVERED ISSUE (from bob-cli-104 landing, proposed by bob-cli-104.9 note #1): bob-plugins 62d37d52 (bob-cli-10a.1, obsidian://bob-ref handler) left two protocol-registration unit tests pinned to the old two-protocol set. On bob-plugins 104d39dd, three consecutive full npm test runs each fail scripts/test-navigation-goto-task-uri.cjs:831 'onload registers both read-only navigation protocols when available' and scripts/test-navigation-open-notes-uri.cjs:691 'onload registers bob-open-notes beside bob-goto-task': actual registration also includes 'bob-ref'. bob-cli-104.9 reproduced the same two failures on clean bob-plugins 44161457. Fix: update both assertions to the three-protocol set (or assert bob-ref separately) and rerun npm test.

[2026-12-17T04:41:11Z · bob-cli-105.land] DISCOVERED ISSUE (bob-cli-105 landing): master CI run 49973031792 on d7a2059d fails the lint job and the macOS lint step only on two clippy-gate errors in code from fce3c56b (bob-cli-10a.4): src/native/highlights_ref/local_links/carry.rs:275 clippy::collapsible_if (if let Some(parent) = staged.parent() { if fs::create_dir_all(parent).is_err() ... }) and src/native/highlights_ref/local_links.rs:237 dry_run_line 'is never used' under cfg(test) (its cfg_attr(not(test), allow(dead_code)) does not cover the lib-test target, and no test calls it). Reproduced locally with the just check clippy gate (cargo clippy --workspace --all-targets --all-features with rustc_gate+clippy_gate); these are the only two errors. A red master blocks the daily release train.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10a.1](bob-cli-10a.1.md) | obsidian://bob-ref handler in bob-navigation-hotkeys | ✓ closed | small | 2026-12-16 | 1 | 0 |
| [bob-cli-10a.2](bob-cli-10a.2.md) | Render-time link ladder for vault paths and plain-text fallbacks | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.3](bob-cli-10a.3.md) | Post-render link gate on every bob-rendered PDF | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.4](bob-cli-10a.4.md) | Carry linked files into \_generated/ref-files | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.5](bob-cli-10a.5.md) | Bake obsidian://bob-ref links for references | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-10a.6](bob-cli-10a.6.md) | Link audit row in bob ref doctor | ✓ closed | small | 2026-12-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10a: Links in bob-rendered PDFs land or print as text [in_progress]"]
    n1["bob-cli-10a.1: obsidian://bob-ref handler in bob-navigation-hotkeys [closed]"]
    n2["bob-cli-10a.2: Render-time link ladder for vault paths and plain-text fallbacks [closed]"]
    n3["bob-cli-10a.3: Post-render link gate on every bob-rendered PDF [closed]"]
    n4["bob-cli-10a.4: Carry linked files into _generated/ref-files [closed]"]
    n5["bob-cli-10a.5: Bake obsidian://bob-ref links for references [closed]"]
    n6["bob-cli-10a.6: Link audit row in bob ref doctor [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n5
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.1/README.md) | [bob-cli-10a.1](bob-cli-10a.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-10a.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.2.md) | [bob-cli-10a.2](bob-cli-10a.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.3/README.md) | [bob-cli-10a.3](bob-cli-10a.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.4/README.md) | [bob-cli-10a.4](bob-cli-10a.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.5/README.md) | [bob-cli-10a.5](bob-cli-10a.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.6/README.md) | [bob-cli-10a.6](bob-cli-10a.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.land/README.md) | [bob-cli-10a](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`20636e2`](https://github.com/bobs-org/bob-cli/commit/20636e2c9837cb31d1111e31d2d4151246481a96) | feat(highlights): land local file links in bob-rendered PDFs | [bob-cli-10a.2](bob-cli-10a.2.md) | 2026-12-16 19:39:42 EST |
| bob-cli | [`d3c35da`](https://github.com/bobs-org/bob-cli/commit/d3c35da9abf581ba7c4b5d35169686d970446e1e) | feat(highlights): post-render link gate on every bob-rendered PDF | [bob-cli-10a.3](bob-cli-10a.3.md) | 2026-12-16 22:07:51 EST |
| bob-cli | [`fce3c56`](https://github.com/bobs-org/bob-cli/commit/fce3c56bfdc7f0f0aa2142070b12181c3a2e8b0a) | feat(highlights): carry linked files into reference storage | [bob-cli-10a.4](bob-cli-10a.4.md) | 2026-12-16 23:02:43 EST |
| bob-cli | [`cf97d27`](https://github.com/bobs-org/bob-cli/commit/cf97d27573a7a905d59bd046afc2eb0fda10c6d9) | feat(highlights): add bob-rendered PDF link audit row to bob ref doctor | [bob-cli-10a.6](bob-cli-10a.6.md) | 2026-12-16 23:04:25 EST |
| bob-cli | [`78f810d`](https://github.com/bobs-org/bob-cli/commit/78f810dc2d10ab88a365203dce37fffc5fe45f4e) | feat(highlights): bake obsidian://bob-ref links for references | [bob-cli-10a.5](bob-cli-10a.5.md) | 2026-12-16 23:47:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.land][1] | Protocol-registration test failures trace to bob-cli-10a.1 commit 62d37d52; confirm epic scope before recording a DISCOVERED ISSUE | 2 |
| read-by | [agent:bob-cli-10a.3][2] | Need epic scope for phase 10a.3 | 1 |
| read-by | [agent:bob-cli-10a.6][3] | need epic status and phase list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-104.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.6/README.md

<!-- sase:referenced-by:end -->
