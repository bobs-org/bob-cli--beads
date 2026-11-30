# Bead: bob-cli-s3 — Capture \`%\` task directives — \`%f\` fresh, and \`%s\` / \`%z\` / \`%p\` replace \`s:\` / \`z:\` / \`$\`

[Bead Pages](../README.md) / bob-cli-s3

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.6t.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.6t.linker.w0.md) · **Assignee:** `bob-cli-s3.land`
**Created:** 2026-11-29 14:26:42 EST · **Closed:** 2026-11-30 01:47:02 EST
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

## Notes

[2026-11-30T06:00:41Z · bob-cli-s3.land] LAND TRIAGE (bob-cli-s3.land): (1) bob-cli-s3.4 PROPOSED FOLLOW-UP (snooze/when.rs:78 still says 'Schedule (s:)') — caused by this epic's migrate copy sweep. The bob-plugins twin 743-snooze-card-model.js:221 already says 'Schedule (%s)', so the Rust/JS twin now diverges. Kept as epic work in the lander's remaining-work tale, no task bead. (2) bob-cli-s3.5 PROPOSED FOLLOW-UP (move_task_blocked_birth formats s:N in src/native/capture/project_note.rs:2343, quoted verbatim at docs/capture.md:6868) — caused by the migrate sweep. Kept as epic work in the same tale, no task bead. (3) Unrelated CI failure found during just check at 946d245c: meetings test row_badge_decodes_without_a_journal_entry is a real-clock date time-bomb (fails since 2026-11-30, passes with BOB_NOW=2026-11-25) — filed as bob-cli-s7 (task(ci), small, ready). Not caused by this epic.

[2026-11-30T06:47:02Z · bob-cli-s3.land] Verified and landed epic bob-cli-s3.

Phases (source + commits): s3.1 registry 4757d508; s3.2 line-owned %s/%z/%p 98d476cc; s3.3 %f/%f0 4904aca6; s3.4 two-stage % completion 6ddb94c9; s3.5 docs/memory 946d245c; s3.6 Mac presentation plus bob-plugins snooze-card twin already reads "Schedule (%s)".

This land tale (plan:202611/land_capture_percent_directives.md):
- §1 Stage 1 % menu now probes candidate_item(request, "") so new-task drafts (Fix sink %, % Fix sink) list enabled Task rows %f %s %z %p; non-task items (URL) still omit the group; lone % still omits it.
- §2 %z picker on new tasks: snooze_target_refusal skips the existing-target guard when creates_new_task; Fix sink %z / %z15 offer enabled full-token replacements; capture -n 'Fix sink %z1530' snoozes until 15:30; past times still teach Schedule (%s).
- §3 copy sweep: when.rs Schedule (%s) matches plugins; move_task_blocked_birth `%s3`; notebook refusals label current %s/%p spellings and gate $ via retired_dollar_level.
- §4 docs: clap grammar: 36; just docs-gen; capture.md / json-outputs / snooze / task-dependencies current-revision claims; remaining s:/z:/$ hits are retirement, historical, or decisions.

Integration: concurrent 2fc3ee2d, af3ba67a, f8538fee needed no change. Item-start \→% alias now opens the full new-task Task group (% Fix sink).

Follow-up triage: s3.4 and s3.5 PROPOSED FOLLOW-UPs were epic-caused and are fixed here (§3.1, §3.2). Unrelated meetings time-bomb native::meetings::tests::row_badge_decodes_without_a_journal_entry remains bob-cli-s7 (not fixed here).

just check: cargo fmt --check and clippy green; cargo test --workspace --no-fail-fast: 8364 passed, 1 failed (the bob-cli-s7 meetings time-bomb). just docs-check passed. No --epic-symbol entries for bob-cli-s3.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-s3.1](bob-cli-s3.1.md) | One directive registry and the three latent \`%\` bugs | ✓ closed | small | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.2](bob-cli-s3.2.md) | \`%s\`, \`%z\`, and \`%p\` replace \`s:\`, \`z:\`, and \`$\` | ✓ closed | large | 2026-11-29 | 1 | 2 |
| [bob-cli-s3.3](bob-cli-s3.3.md) | \`%f\` and \`%f0\` fresh capture | ✓ closed | large | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.4](bob-cli-s3.4.md) | Two-stage \`%\` completion with live descriptions | ✓ closed | large | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.5](bob-cli-s3.5.md) | Documentation sweep and memory | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [bob-cli-s3.6](bob-cli-s3.6.md) | Bob Mac Capture presentation | ✓ closed | small | 2026-11-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s3: Capture `%` task directives — `%f` fresh, and `%s` / `%z` / `%p` replace `s:` / `z:` / `$` [closed]"]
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
| [bbugyi200.apollo.bob-cli-s3.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.2.md) | [bob-cli-s3.2](bob-cli-s3.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-s3.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.3.md) | [bob-cli-s3.3](bob-cli-s3.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.4.md) | [bob-cli-s3.4](bob-cli-s3.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.5/README.md) | [bob-cli-s3.5](bob-cli-s3.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.6.md) | [bob-cli-s3.6](bob-cli-s3.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-s3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.land.md) | [bob-cli-s3](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4757d50`](https://github.com/bobs-org/bob-cli/commit/4757d5084eaed3845e1986939c58c34f35203364) | feat(capture): centralize capture directive registry | [bob-cli-s3.1](bob-cli-s3.1.md) | 2026-11-29 15:35:28 EST |
| bob-cli | [`98d476c`](https://github.com/bobs-org/bob-cli/commit/98d476cc3ae54cdc1f7800ab1499408795099cec) | feat(capture)!: apply %s/%p/%z task directives at either edge | [bob-cli-s3.2](bob-cli-s3.2.md) | 2026-11-29 19:21:25 EST |
| bob-plugins | [`bob-plugins@460476d`](https://github.com/bobs-org/bob-plugins/commit/460476d895453be603be7ed09f5d1cdf15672535) | feat(navigation): teach Schedule (%s) in snooze-card same-day copy | [bob-cli-s3.2](bob-cli-s3.2.md) | 2026-11-29 19:22:11 EST |
| bob-cli | [`4904aca`](https://github.com/bobs-org/bob-cli/commit/4904aca6219d8c09851515ff320d9c86f44649c6) | feat(capture): add %f/%f0 fresh task directives | [bob-cli-s3.3](bob-cli-s3.3.md) | 2026-11-29 20:41:35 EST |
| bob-cli | [`6ddb94c`](https://github.com/bobs-org/bob-cli/commit/6ddb94c90c6cbba3d5c0a265614a1a7e99ca1c17) | feat(capture): add directive completion menus | [bob-cli-s3.4](bob-cli-s3.4.md) | 2026-11-29 23:09:57 EST |
| bob-cli | [`946d245`](https://github.com/bobs-org/bob-cli/commit/946d245c3f6a219621f9772899a6d69fa3fa0e4e) | docs(s3.5): sweep docs and memory to the % capture-directive family | [bob-cli-s3.5](bob-cli-s3.5.md) | 2026-11-29 23:53:18 EST |
| bob-mac-capture | [`bob-mac-capture@07afec4`](https://github.com/bobs-org/bob-mac-capture/commit/07afec417fd167267592a22de083b69ec870a8b3) | feat(capture): present % task directive groups, fresh tint, and snooze rows | [bob-cli-s3.6](bob-cli-s3.6.md) | 2026-11-30 00:33:15 EST |
| bob-cli | [`cdd2b8f`](https://github.com/bobs-org/bob-cli/commit/cdd2b8f601cac69be1bc96313192f087acaef99e) | fix(capture): offer Task % directives on new-task drafts | [bob-cli-s3](README.md) | 2026-11-30 01:48:33 EST |
| bob-cli--plans | [`bob-cli--plans@84ee6ca`](https://github.com/bobs-org/bob-cli--plans/commit/84ee6ca7de08c2c2ba28ffbfd9d06b717314b9d2) | docs(plans): mark bob-cli-s3 percent-directives epic done | [bob-cli-s3](README.md) | 2026-11-30 01:49:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s3.5][1] | Need parent epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.5/README.md

<!-- sase:referenced-by:end -->
