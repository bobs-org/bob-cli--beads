# Bead: bob-cli-1t — Named-Pomodoro capture targeting (\`@route:id#pomodoro\`)

[Bead Pages](../README.md) / bob-cli-1t

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fk](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0fk.md) · **Assignee:** `bob-cli-1t.land`
**Created:** 2026-08-28 12:37:06 EDT · **Closed:** 2026-08-28 14:06:35 EDT
**Plan:** [202608/capture\_named\_pomodoro.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_named_pomodoro.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/capture_named_pomodoro.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_named_pomodoro.md

<!-- sase:links:end -->

## Description

A capture can name exactly which Pomodoro in today's daily note receives its task link, using a typeable slug that supports multi-word names, with excellent Bob Mac Capture completion that also offers unnamed Pomodoros and names them in place.

## Notes

[2026-08-28T18:06:35Z · bob-cli-1t.land] Verified all five phases against the plan, the source, and the shipped commits (cc4c9a3, 9b7282d, a03bd58, 50a69c3 in bob-cli; c9f2e9f in bob-mac-capture); every child note's claims hold up.

Code review: selector grammar has one owner (capture_language::selector_slug / is_selector_component), and the capture_pomodoros scanner matches task-status-cycler's parsePomodoroEntryLineParts rule for rule (leading placeholder-or-time-range, ^[ \t]*—[ \t]*(.*)$ name tail, slug, selectable, child_count, single-open-timed is_current), so Bob and Obsidian cannot disagree about what a named Pomodoro is. select_named is open-only with whole-slug-beats-first-prefix precedence; the timed.len() > 1 guard now applies only to the two implicit variants; capture-pomodoro-name writes through collect_done::atomic_write (same-directory temp + rename) and re-scans before reporting success; capture-complete collapses duplicate slugs and appends never-filtered nameable rows.

just all is green: cargo fmt --check, clippy (6 warnings, all pre-existing in dataview/plugins/projects/task_status_hooks/vault_sync), and 1187 tests across all suites. bob-mac-capture's macOS 26 SwiftPM CI run 33196599944 passed every job for c9f2e9f, which closes the gap bob-cli-1t.5 flagged as unverifiable on Linux (lint, build, test including BobMacCaptureTests, bundle, signature, launch smoke).

Manual end-to-end on a fixture vault: capture-pomodoros JSON/human and -a; '@dev:x#memory' reaching MEMORY over an earlier MEMORY WORK prefix match while skipping the current timed Pomodoro, and '#memory-w' reaching MEMORY WORK; unknown-name slug list, completed-only, and empty-'#' errors verbatim as designed; capture-pomodoro-name canonicalizing '  deep   work ' to DEEP WORK/deep-work with exactly one changed line, then refusing already-named, completed, and stale refs write-free; capture-complete after '#' returning named-then-nameable rows with refs, badges and match_count. Compatibility invariants re-checked live: '@@dev:x#bugs' still errors as an unsupported global destination, capture-rewrite leaves a PomodoroTask marker unabsorbed, a trailing bare '#' is still a pomodoro_note, '@dev#sec:x' is still a bullet and '@dev+id#sec' still a sub-bullet, and '@dev:id#' is incomplete with needs ["pomodoro_name"]. CLI rules hold: alphabetized subcommands and options, a short alias on every long option, colored-when-tty output. Docs and README rows, the install-smoke list, and the capture --help example are all in place.

Integration: nothing landed anywhere between the epic's first commit and this landing. bob-cli master contains only the epic's four commits after cc4c9a3 and is level with origin; bob-mac-capture's previous commit predates the epic by three days; bob-plugins' 2026-08-28 commits (bab14b0, 59855bd, b57e485) all landed before the epic started and touch only bob-navigation-hotkeys, leaving the ported parity source untouched since 66d97cc. Checked the recently landed work that could conflict: '9b534e3 fix(capture): start scheduled captures blocked' composes correctly — '@dev:x-id#bugs body s:3' writes a [?] Blocked task with [scheduled::] and links it under BUGS; task_status_hooks::scan_pomodoros collects task references and shares only pomodoros_section_range with the new scanner, so it duplicates nothing; the Pomodoro glossary strand already documents the ' — NAME' suffix (78e219b) and needs no update.

Follow-ups: bob-cli-1t.5's PROPOSED FOLLOW-UP is real but not a flake — testCancellationTerminatesProcess and testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout fail deterministically on Linux across two consecutive runs while macOS CI is green, and both predate the epic (9030832/88cc781); c9f2e9f's macOS-only Package.swift split merely made them observable. Filed as bob-cli-1u (ci, large, ready). Separately found that all five epic commits carry SASE_PLAN=[202608/highlights_annotation_tasks_section.md] instead of this epic's plan, because capture_named_pomodoro.md is machine-local and absent from the bob-cli--plans store; filed as bob-cli-1v (bug, large, ready) and linked to bob-cli-y. sase bead epic-symbols bob-cli-1t reports no entries; this project has no symvision recipe or binary.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-1t.1](bob-cli-1t.1.md) | Pomodoro ledger scanner and \`bob capture-pomodoros\` | ✓ closed | medium | 2026-08-28 | 1 | 1 |
| [bob-cli-1t.2](bob-cli-1t.2.md) | \`@route:id#pomodoro\` grammar and capture execution | ✓ closed | medium | 2026-08-28 | 1 | 1 |
| [bob-cli-1t.3](bob-cli-1t.3.md) | \`bob capture-pomodoro-name\` write command | ✓ closed | medium | 2026-08-28 | 1 | 1 |
| [bob-cli-1t.4](bob-cli-1t.4.md) | \`capture-complete\` Pomodoro-name context | ✓ closed | medium | 2026-08-28 | 1 | 1 |
| [bob-cli-1t.5](bob-cli-1t.5.md) | Bob Mac Capture Pomodoro-name completion and naming prompt | ✓ closed | medium | 2026-08-28 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1t: Named-Pomodoro capture targeting (`@route:id#pomodoro`) [closed]"]
    n1["bob-cli-1t.1: Pomodoro ledger scanner and `bob capture-pomodoros` [closed]"]
    n2["bob-cli-1t.2: `@route:id#pomodoro` grammar and capture execution [closed]"]
    n3["bob-cli-1t.3: `bob capture-pomodoro-name` write command [closed]"]
    n4["bob-cli-1t.4: `capture-complete` Pomodoro-name context [closed]"]
    n5["bob-cli-1t.5: Bob Mac Capture Pomodoro-name completion and naming prompt [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1t.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1t.1/README.md) | [bob-cli-1t.1](bob-cli-1t.1.md) | 1 |
| [bbugyi200.athena.bob-cli-1t.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1t.2/README.md) | [bob-cli-1t.2](bob-cli-1t.2.md) | 1 |
| [bbugyi200.athena.bob-cli-1t.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1t.3/README.md) | [bob-cli-1t.3](bob-cli-1t.3.md) | 1 |
| [bbugyi200.athena.bob-cli-1t.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1t.4/README.md) | [bob-cli-1t.4](bob-cli-1t.4.md) | 1 |
| [bbugyi200.athena.bob-cli-1t.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1t.5/README.md) | [bob-cli-1t.5](bob-cli-1t.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cc4c9a3`](https://github.com/bobs-org/bob-cli/commit/cc4c9a38684e2ed70af7c65df745029a03aa6503) | feat(capture): list pomodoro ledger entries | [bob-cli-1t.1](bob-cli-1t.1.md) | 2026-08-28 12:55:02 EDT |
| bob-cli | [`9b7282d`](https://github.com/bobs-org/bob-cli/commit/9b7282d8b2bba90c798ce0143c55c988e615a841) | feat(capture): add @route:id#pomodoro named targeting | [bob-cli-1t.2](bob-cli-1t.2.md) | 2026-08-28 13:16:57 EDT |
| bob-cli | [`a03bd58`](https://github.com/bobs-org/bob-cli/commit/a03bd58070857ea56434a4cc042aa13a725354e8) | feat(capture): add bob capture-pomodoro-name write command | [bob-cli-1t.3](bob-cli-1t.3.md) | 2026-08-28 13:17:04 EDT |
| bob-cli | [`50a69c3`](https://github.com/bobs-org/bob-cli/commit/50a69c394da1ce479debd9e0e1bc2d5a42e4461c) | feat(capture): complete pomodoro-name completions | [bob-cli-1t.4](bob-cli-1t.4.md) | 2026-08-28 13:27:30 EDT |
| bob-mac-capture | [`bob-mac-capture@c9f2e9f`](https://github.com/bobs-org/bob-mac-capture/commit/c9f2e9f6627315bb9148c3a81b457bf10389dd9b) | feat(capture): add Pomodoro-name completion and naming prompt | [bob-cli-1t.5](bob-cli-1t.5.md) | 2026-08-28 13:51:14 EDT |
