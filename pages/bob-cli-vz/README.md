# Bead: bob-cli-vz — Google Keep mark in the capture panel

[Bead Pages](../README.md) / bob-cli-vz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.i4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.i4.md) · **Assignee:** `bob-cli-vz.land`
**Created:** 2026-12-08 11:09:01 EST
**Plan:** [202612/capture\_panel\_keep\_mark.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_keep_mark.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_keep_mark.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_keep_mark.md

<!-- sase:links:end -->

## Description

The Mac capture panel shows a gold Keep bulb with a count in exactly the cases, and for the same reason, as the Obsidian footer's Keep segment, because both follow one rule that bob owns and pins with conformance vectors.

## Notes

[2026-12-08T20:01:52Z · bryanbugyi34@gmail.com] The epic lander agent should make sure to fix the issue described by the ^fix-gkeep-cap-icon-style task in the ~/bob/bob.md file before landing.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vz.1](bob-cli-vz.1.md) | bob computes keep.indicator with conformance vectors | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-vz.2](bob-cli-vz.2.md) | Pin the Obsidian footer's Keep segment to K1-K14 | ✓ closed | small | 2026-12-08 | 1 | 0 |
| [bob-cli-vz.3](bob-cli-vz.3.md) | Keep status decode, client, policy, tone, and presentation (CaptureCore) | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-vz.4](bob-cli-vz.4.md) | KeepStatusStore, the Keep mark view, Settings, and docs (BobMacCapture) | ◐ in_progress | medium | 2026-12-08 | 1 | 9 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vz: Google Keep mark in the capture panel [in_progress]"]
    n1["bob-cli-vz.1: bob computes keep.indicator with conformance vectors [closed]"]
    n2["bob-cli-vz.2: Pin the Obsidian footer's Keep segment to K1-K14 [closed]"]
    n3["bob-cli-vz.3: Keep status decode, client, policy, tone, and presentation (CaptureCore) [closed]"]
    n4["bob-cli-vz.4: KeepStatusStore, the Keep mark view, Settings, and docs (BobMacCapture) [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vz.1/README.md) | [bob-cli-vz.1](bob-cli-vz.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vz.2/README.md) | [bob-cli-vz.2](bob-cli-vz.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-vz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.3.md) | [bob-cli-vz.3](bob-cli-vz.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-vz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.4.md) | [bob-cli-vz.4](bob-cli-vz.4.md) | 9 |
| [bbugyi200.apollo.bob-cli-vz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vz.land/README.md) | [bob-cli-vz](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`880368e`](https://github.com/bobs-org/bob-cli/commit/880368ed97e37195524fcdffedb7429dd7dd2e28) | feat(gkeep): add keep.indicator to status JSON | [bob-cli-vz.1](bob-cli-vz.1.md) | 2026-12-08 11:54:53 EST |
| bob-mac-capture | [`bob-mac-capture@de1b652`](https://github.com/bobs-org/bob-mac-capture/commit/de1b652684a429250a94d6cee19b7b5d0ae9c8c5) | feat(mac-capture): Keep status decode, client lane, policy, tone, and presentation | [bob-cli-vz.3](bob-cli-vz.3.md) | 2026-12-08 12:36:45 EST |
| bob-mac-capture | [`bob-mac-capture@7418f43`](https://github.com/bobs-org/bob-mac-capture/commit/7418f43ab4fc2cbdc3076ea02fc216e5b3fbf3d1) | feat(mac-capture): add Keep status store and title-row mark | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 13:59:22 EST |
| bob-mac-capture | [`bob-mac-capture@d40eb22`](https://github.com/bobs-org/bob-mac-capture/commit/d40eb224b8b0425a1338a6ce2247cb62b6d2523e) | fix(capture): handle copy follow-ups in task ID prompt | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 14:19:29 EST |
| bob-mac-capture | [`bob-mac-capture@412c04b`](https://github.com/bobs-org/bob-mac-capture/commit/412c04b59e329e3a4162fa7c45e0db345a559f4d) | test(mac-capture): fix picker context argument order | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 15:02:29 EST |
| bob-mac-capture | [`bob-mac-capture@4a40773`](https://github.com/bobs-org/bob-mac-capture/commit/4a407736d3eb59beeafb6590b84adbc04b5a8a4d) | fix(mac-capture): clear stale Keep status after unchanged refresh | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 17:25:55 EST |
| bob-mac-capture | [`bob-mac-capture@aa85a09`](https://github.com/bobs-org/bob-mac-capture/commit/aa85a096421f09aa289781d0272f7db4d1c530f7) | test(capture): select idless move row in copy intent test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 19:11:35 EST |
| bob-mac-capture | [`bob-mac-capture@35735dd`](https://github.com/bobs-org/bob-mac-capture/commit/35735dd420486329b87e6512893159affe4dde11) | test(capture): select idless move row after card opens | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 19:54:33 EST |
| bob-mac-capture | [`bob-mac-capture@d749495`](https://github.com/bobs-org/bob-mac-capture/commit/d7494956143743d433e1f88001cb05c6896cfb3a) | test(capture): await compatibility probe in pull-in test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 21:43:51 EST |
| bob-mac-capture | [`bob-mac-capture@5af3e78`](https://github.com/bobs-org/bob-mac-capture/commit/5af3e78d14d30ffce538abf536cf23d35e2291a9) | test(capture): stabilize relation rewrite timeout test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 23:17:19 EST |
| bob-mac-capture | [`bob-mac-capture@3ab49ed`](https://github.com/bobs-org/bob-mac-capture/commit/3ab49ed962c684e93a08b705fabbada8cf47dc67) | test(capture): make relation label race test deterministic | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-09 00:46:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vz.1][1] | Need parent epic DECISIONS, notes, and whether earlier work landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vz.1/README.md

<!-- sase:referenced-by:end -->
