# Bead: bob-cli-10 — Task-section capture targeting with \`@route+block-id#section\`

[Bead Pages](../README.md) / bob-cli-10

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.085](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.085.md) · **Assignee:** `bob-cli-10.land`
**Created:** 2026-08-19 16:04:38 EDT · **Closed:** 2026-08-19 18:23:34 EDT
**Plan:** [202608/capture\_task\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_task_sections.md)

## Description

Typing `@foo+bar#requirements` in `bob capture` or the Bob Mac Capture panel files the captured note under the `REQUIREMENTS` bullet of the `^bar` task in `foo.md`, with `#`-triggered completion that lists that task's real sections.

## Notes

[2026-08-19T22:23:34Z · bob-cli-10.land] Verified all five closed phases against their notes, the linked plan, source, and commits. No child note was left unaddressed. There were no PROPOSED FOLLOW-UP entries and no lost notes.

bob-cli-10.1 / d138e5a: src/native/capture_task_sections.rs is the sole owner of the plugin title whitelist (PROJECT_SECTION_TITLE_RE plus at-least-one-letter), checkbox strip, slug, nearest-shallower direct-child scan, whole-slug-then-prefix matching, and section insertion geometry reusing capture.rs helpers. Empty-section lookahead is intentionally omitted and documented. Module registered after capture_task_id with no CLI in that commit.

bob-cli-10.2 / 8f95e87: CaptureKind::SubBullet carries Option<TaskSectionSelector>; MarkerParse populates block_id and section together; capture-parse reports span sub_bullet_section and need task_section. @foo+bar#req is a complete sub_bullet; @foo+bar# / @foo+#req / @foo+# are incomplete with ordered needs. Distinct usage errors for empty selector, disallowed chars, empty block-id with a selector, and empty route. Completion after # is task_section. Bare trailing # stays Pomodoro-note; @route#Ideas stays note-bullet; ^ / : / :: unchanged.

bob-cli-10.3 / 3d5c59b: plan_sub_bullet_capture resolves the section and inserts at section block-end (managed-log guard, section indent). -S/--task-section TITLE matches the whole title exactly and case-insensitively, requires --route plus --task/--task-ref, conflicts with --section. parent_section is reported in JSON (omitted for plain @route+id) and as a cyan · TITLE suffix. No-match lists titles with a unique close-match suggestion; no-sections has its own message; parent lookup errors still win. Fail-closed grammar guard was replaced by real insertion.

bob-cli-10.4 / 54e4d21: read-only bob capture-task-sections (exactly one of -i/--block-id or -t/--task-ref; schema_version 1 with title/slug/line/child_count/depth=1) and capture-complete task_section candidates (slug replacement, prefix-then-substring ranking, empty success for @route+#, one bounded warning for an unresolvable parent). Registered in native.rs, runner.rs, justfile install-smoke, README command table, and help tables.

bob-cli-10.5 / bob-mac-capture 17720b3: task_section context, sub_bullet_section span mapping, shouldRequestCompletion includes task_section, ungrouped list (task grouping stays task-only), fake-bob fixtures, README, CaptureCoreTests and CapturePanelModelTests. App/BobMacCaptureTests cannot run on this Linux host (no AppKit); CaptureCore compiled.

Integration: no non-epic commits on bob-cli, bob-mac-capture, or bob-plugins since d138e5a (first epic commit). Workspace master matches origin/master; not a PR. 10.3 landed on top of 10.4 so the scanner CLI and insertion share one module. persist-canceled-draft-stash predates 10.5 and needs no extra wiring. No other in-progress epics. just fmt, just lint, just test (626 unit + 365 CLI + parity), and git diff --check passed. sase bead epic-symbols bob-cli-10 listed no entries.

Declined: the no-block-id error hint `bob capture-task-sections -r <route>` omits --task-ref. Not remaining epic work — the error already lists the task's titles, --task-ref is a hidden picker flag, and the plan only required directing callers to capture-task-sections.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10.1](bob-cli-10.1.md) | Shared task-section scanner in bob-cli | ✓ closed | small | 2026-08-19 | 1 | 1 |
| [bob-cli-10.2](bob-cli-10.2.md) | Three-component \`@route+block-id#section\` marker grammar | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [bob-cli-10.3](bob-cli-10.3.md) | Task-section resolution and insertion in \`bob capture\` | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [bob-cli-10.4](bob-cli-10.4.md) | \`bob capture-task-sections\` and \`task\_section\` completion | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [bob-cli-10.5](bob-cli-10.5.md) | \`#\`-triggered task-section completion in Bob Mac Capture | ✓ closed | medium | 2026-08-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10: Task-section capture targeting with `@route+block-id#section` [closed]"]
    n1["bob-cli-10.1: Shared task-section scanner in bob-cli [closed]"]
    n2["bob-cli-10.2: Three-component `@route+block-id#section` marker grammar [closed]"]
    n3["bob-cli-10.3: Task-section resolution and insertion in `bob capture` [closed]"]
    n4["bob-cli-10.4: `bob capture-task-sections` and `task_section` completion [closed]"]
    n5["bob-cli-10.5: `#`-triggered task-section completion in Bob Mac Capture [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-10.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-10.1/README.md) | [bob-cli-10.1](bob-cli-10.1.md) | 1 |
| [bbugyi200.athena.bob-cli-10.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-10.2/README.md) | [bob-cli-10.2](bob-cli-10.2.md) | 1 |
| [bbugyi200.athena.bob-cli-10.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-10.3/README.md) | [bob-cli-10.3](bob-cli-10.3.md) | 1 |
| [bbugyi200.athena.bob-cli-10.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-10.4/README.md) | [bob-cli-10.4](bob-cli-10.4.md) | 1 |
| [bbugyi200.athena.bob-cli-10.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-10.5/README.md) | [bob-cli-10.5](bob-cli-10.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d138e5a`](https://github.com/bobs-org/bob-cli/commit/d138e5a83965a3a676b5ee392a1162bcfae3a775) | feat(capture): add shared task-section scanner module | [bob-cli-10.1](bob-cli-10.1.md) | 2026-08-19 16:25:37 EDT |
| bob-cli | [`8f95e87`](https://github.com/bobs-org/bob-cli/commit/8f95e87b5eb2403676ab12a898840dad00de5ad4) | feat(capture): parse @route+block-id#section sub-bullet markers | [bob-cli-10.2](bob-cli-10.2.md) | 2026-08-19 16:50:11 EDT |
| bob-cli | [`54e4d21`](https://github.com/bobs-org/bob-cli/commit/54e4d213bb27882239e9e61669c81c08dca00d33) | feat(capture): add capture-task-sections and task\_section completion | [bob-cli-10.4](bob-cli-10.4.md) | 2026-08-19 17:37:41 EDT |
| bob-cli | [`3d5c59b`](https://github.com/bobs-org/bob-cli/commit/3d5c59b708e146ddaa71f08ff28ec83ccb203f7c) | feat(capture): insert captured bullets under a selected task section | [bob-cli-10.3](bob-cli-10.3.md) | 2026-08-19 17:48:04 EDT |
| bob-mac-capture | [`bob-mac-capture@17720b3`](https://github.com/bobs-org/bob-mac-capture/commit/17720b39aec1836ba0bbf4c2292eeb3d294ce7bf) | feat(capture): complete task sections after @route+block-id# | [bob-cli-10.5](bob-cli-10.5.md) | 2026-08-19 18:03:22 EDT |
