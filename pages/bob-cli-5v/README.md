# Bead: bob-cli-5v — Every bob capture (and each Mac live preview) eagerly reads the whole vault via DependencyContext::new

[Bead Pages](../README.md) / bob-cli-5v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.0p.cld` · **Size:** medium
**Created:** 2026-10-09 10:45:55 EDT · **Closed:** 2026-10-09 12:23:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6k][1] | Sibling whole-vault read cost in bob capture; a shared lighter vault index could address both |
| related | [bead:bob-cli-gc][2] | Earlier fix removed eager whole-vault discovery from every capture; this is the remaining close-path latency. |
| related | [bead:bob-cli-sl][3] | Earlier fix that stopped capture from eagerly reading the whole vault via DependencyContext; same dependency-discovery surface |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6k/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gc/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sl/README.md

<!-- sase:links:end -->

## Description

\## What is wrong

Every `bob capture` batch, including each Bob Mac Capture live-preview `bob capture --dry-run`, reads and parses the whole vault before planning anything, even for a plain `hello` draft that never touches a dependency.

- Root cause: `src/native/capture/plan.rs:84` builds `DependencyContext::new(&request.bob_dir, today)` unconditionally for every batch. `DependencyContext::new` (`src/native/capture/dependencies.rs:43-61`) calls `capture_dependency_tasks::discover(bob_dir)` eagerly. That function reads every Markdown note (`fs::read_to_string`), task-scans it, and computes block-ID suggestions for every task that lacks an ID.
- Introduced by 6718111 (2026-10-03, "implement staged capture writer with dependency parsing").
- `!note:block-id` items then read the whole vault a second time: `staged_snapshot_for_recovery` → `DependencyContext::recovery_base_snapshot` (`dependencies.rs:65-86`) walks and re-reads every note.

\## Evidence (apollo, warm page cache, copy of the live vault: 6,207 .md files, 13.4 MB)

Measured with a release build of master b566ba4:

| draft (`bob capture --dry-run --format json`) | eager (HEAD) | discover skipped (prototype hack) | tiny vault (5 notes) |
| --- | --- | --- | --- |
| `hello` | 0.22-0.27 s | 0.04 s | <0.01 s |
| `=x` | 0.28 s | 0.04 s | 0.01 s |
| `!sase:fix-apollo` | 0.37-0.41 s | (needs resolver) | 0.02 s |

- `strace -e openat`: `hello` opens 5,071 vault .md files; `!sase:fix-apollo` opens 10,125, because the vault is read twice.
- `strace -k` puts the reads in `bob_cli::native::capture_dependency_tasks::discover`.
- Raw costs for comparison: a sequential `cat` of all notes takes 0.19 s; a directory walk plus stat takes 0.03 s; a parallel `rg -l dependsOn` takes 0.03 s.

\## Impact

Bob Mac Capture spawns `capture --dry-run` after every 50 ms typing pause (`CapturePanelModel.swift` debounce). Almost all of each preview's latency is now spent reading notes the draft never uses. This contradicts the thin-client decision's "~5 ms dry-run spawn" premise. Every CLI capture and submit pays the same cost.

\## Suggested fix

- Build `DependencyContext.discovered` lazily, only when an item needs it (`&`, `!`, a selected/explicit dependent).
- Resolve `!`/`&` notes from a walk-only `NoteIndex` where possible.
- Share one batch-scoped vault snapshot between discovery and `!` dependent recovery so the vault is read at most once.
- Optionally read in parallel, with a `memchr` prefilter (`dependsOn`, `id::`) so only candidate notes are parsed for recovery.

Add a regression test that a plain capture does not read unrelated notes (for example, a fixture with an unreadable or poisoned note that only discovery would touch).

---

\## Bug

- **Location:** `src/native/capture/plan.rs:84 (DependencyContext::new → capture_dependency_tasks::discover, src/native/capture/dependencies.rs:43-86)`

BOB_DIR=<full vault copy> BOB_NOW='2026-10-09 10:10:00' bob capture --dry-run --format json -- 'hello' takes ~0.25 s and strace shows 5,071 .md opens; the same command against a 5-note vault takes <0.01 s, and a build with discovery skipped takes 0.04 s on the full vault.

Every capture and every Bob Mac Capture live-preview spawn pays ~0.2 s (apollo) of vault I/O it does not use; '!' items read the vault twice (~0.4 s).

## Notes

[2026-10-09T16:23:02Z · bob-cli-5w.1] Fixed by bob-cli-5w.1 snapshot phase: DependencyContext::new does no I/O (lazy OnceLock settings/discover/catalog/previous_daily/dependents); !/& resolve from walk-only NoteIndex over the discover path set; recovery uses one batch-scoped parallel prefiltered DependentsSnapshot (memchr dependsOn|id::) with per-item staged overlay; ! recovery gated on staged [id::] (canonical-only dependents left to hooks). Apollo timings: hello 6-7ms, =x 6-8ms, ! 135-162ms. Equivalence unit test + 3 CLI guard tests added; capture suites green (lib capture 853, cli capture 518+3).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5v: Every bob capture (and each Mac live preview) eagerly reads the whole vault via DependencyContext::new [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5w.1][1] | snapshot phase says this is bead bob-cli-5v work - need scope | 1 |
| read-by | [agent:research.0p.final][2] | Verify perf bug filed by cld research for consolidated auto dependent link report | 1 |
| read-by | [agent:research.7b.cld][3] | Find existing capture latency work to cite and avoid duplicating in perf research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0p.final/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7b.cld/README.md

<!-- sase:referenced-by:end -->
