# Bead: bob-cli-s3 — Capture \`%\` task directives — \`%f\` fresh, and \`%s\` / \`%z\` / \`%p\` replace \`s:\` / \`z:\` / \`$\`

[Bead Pages](../README.md) / bob-cli-s3

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.6t.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.6t.linker.w0.md) · **Assignee:** `bob-cli-s3.land`
**Created:** 2026-11-29 14:26:42 EST
**Plan:** [202611/capture\_percent\_task\_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/capture_percent_task_directives.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md

<!-- sase:links:end -->

## Description

Capture answers every "how" question with one `%` sigil: `%f` / `%f0` create a task that is already reviewed (fresh Next, or fresh Ready P0) so it skips today's GTD walk, and `%s<N>`, `%z<when>`, and `%p<N>` replace the trailing-only `s:<N>`, `z:<when>`, and `$<N>` markers with byte-identical behavior. Old spellings fail loudly with one-click rewrites, and the `%` menu teaches each directive with live, bob-computed descriptions on the CLI, in shell completion, and in Bob Mac Capture.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-s3.1](bob-cli-s3.1.md) | One directive registry and the three latent \`%\` bugs | ✓ closed | small | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.2](bob-cli-s3.2.md) | \`%s\`, \`%z\`, and \`%p\` replace \`s:\`, \`z:\`, and \`$\` | ✓ closed | large | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.3](bob-cli-s3.3.md) | \`%f\` and \`%f0\` fresh capture | ✓ closed | large | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.4](bob-cli-s3.4.md) | Two-stage \`%\` completion with live descriptions | ✓ closed | large | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.5](bob-cli-s3.5.md) | Documentation sweep and memory | ✓ closed | medium | 2026-11-29 | 1 | 0 |
| [bob-cli-s3.6](bob-cli-s3.6.md) | Bob Mac Capture presentation | ✓ closed | small | 2026-11-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s3: Capture `%` task directives — `%f` fresh, and `%s` / `%z` / `%p` replace `s:` / `z:` / `$` [in_progress]"]
    n1["bob-cli-s3.1: One directive registry and the three latent `%` bugs [closed]"]
    n2["bob-cli-s3.2: `%s`, `%z`, and `%p` replace `s:`, `z:`, and `$` [closed]"]
    n3["bob-cli-s3.3: `%f` and `%f0` fresh capture [closed]"]
    n4["bob-cli-s3.4: Two-stage `%` completion with live descriptions [closed]"]
    n5["bob-cli-s3.5: Documentation sweep and memory [closed]"]
    n6["bob-cli-s3.6: Bob Mac Capture presentation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n4 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s3.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.1/README.md) | [bob-cli-s3.1](bob-cli-s3.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.2.md) | [bob-cli-s3.2](bob-cli-s3.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.3.md) | [bob-cli-s3.3](bob-cli-s3.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.4.md) | [bob-cli-s3.4](bob-cli-s3.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.5/README.md) | [bob-cli-s3.5](bob-cli-s3.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-s3.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.6.md) | [bob-cli-s3.6](bob-cli-s3.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.land/README.md) | [bob-cli-s3](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4757d50`](https://github.com/bobs-org/bob-cli/commit/4757d5084eaed3845e1986939c58c34f35203364) | feat(capture): centralize capture directive registry | [bob-cli-s3.1](bob-cli-s3.1.md) | 2026-11-29 15:35:28 EST |
| bob-cli | [`98d476c`](https://github.com/bobs-org/bob-cli/commit/98d476cc3ae54cdc1f7800ab1499408795099cec) | feat(capture)!: apply %s/%p/%z task directives at either edge | [bob-cli-s3.2](bob-cli-s3.2.md) | 2026-11-29 19:21:25 EST |
| bob-cli | [`4904aca`](https://github.com/bobs-org/bob-cli/commit/4904aca6219d8c09851515ff320d9c86f44649c6) | feat(capture): add %f/%f0 fresh task directives | [bob-cli-s3.3](bob-cli-s3.3.md) | 2026-11-29 20:41:35 EST |
| bob-cli | [`6ddb94c`](https://github.com/bobs-org/bob-cli/commit/6ddb94c90c6cbba3d5c0a265614a1a7e99ca1c17) | feat(capture): add directive completion menus | [bob-cli-s3.4](bob-cli-s3.4.md) | 2026-11-29 23:09:57 EST |
| bob-mac-capture | [`bob-mac-capture@07afec4`](https://github.com/bobs-org/bob-mac-capture/commit/07afec417fd167267592a22de083b69ec870a8b3) | feat(capture): present % task directive groups, fresh tint, and snooze rows | [bob-cli-s3.6](bob-cli-s3.6.md) | 2026-11-30 00:33:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s3.5][1] | Need parent epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.5/README.md

<!-- sase:referenced-by:end -->
