# Bead: bob-cli-sl — Cache task-link completion's dependency-task discovery instead of rescanning every note

[Bead Pages](../README.md) / bob-cli-sl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.land.md) · **Size:** large
**Created:** 2026-12-01 07:25:50 EST · **Closed:** 2026-12-03 03:46:39 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5v][1] | Earlier fix that stopped capture from eagerly reading the whole vault via DependencyContext; same dependency-discovery surface |
| related | [bead:bob-cli-s9.10.1.7][2] | Proposing phase: capture-facts measured task-link completion at ~200 ms and deferred it pending a populating-writer decision |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5v/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.10.1.7.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.10.1.7 (capture-facts phase, PROPOSED FOLLOW-UP note #2); triaged by the bob-cli-s9.10.1 land agent.

\## What is slow

Every task-link completion slot in capture (`((`, `&`, and `*` task pickers) calls
`capture_dependency_tasks::discover` (src/native/capture_dependency_tasks.rs), which
re-reads and task-scans every vault note (~6,000 on athena's real vault) with
`note_tasks::scan`, block-id collection, and suggestion minting. On athena (release
build, master after 7932d531) a task-link completion takes ~200 ms median; cold, warm,
bypass (`BOB_NO_CACHE=1`), and the pre-capture-facts build all measure the same,
because no vault-cache namespace covers this parser.

\## Why it was not done in the cache epic

`bob __complete` is read-only for the shared vault cache by policy (c207dda5, d3bb205c,
and 1d05649c's scoped `CompletionReadOnlyGuard`): completion may reuse a warm envelope
but never persists one. `discover` uses the `note_tasks` grammar, not the Dataview
Tasks parser, so it cannot simply read the existing `tasks` namespace. A
dependency-task-facts namespace consumed only by completion would never be populated,
so the work needs a design choice: which writable reader populates per-note
dependency-task facts (for example a capture write path or an existing read command),
or whether `discover` can be re-expressed over the existing `tasks`/`snapshot-facts`
facts. Capture writes (`capture/dependencies.rs`, `capture_task_id.rs`) must keep fresh
reads.

\## Done when

Task-link completion on a warm cache avoids re-reading unchanged notes, with outputs
byte-identical to `BOB_NO_CACHE=1`, a cross-binary invalidation test per the shared
cache contract (docs/develop/vault-cache.md), and completion still never writing cache
state.

---

\## Feature proposal

Give capture_dependency_tasks::discover (task-link completion for ((, &, *) per-note cached facts from the shared vault cache, populated by a writable reader since completion is read-only, so warm completions stop re-reading ~6,000 notes (~200 ms on athena).

The bob-cli-s9.10.1 capture-facts phase found completion is read-only for the vault cache by policy (c207dda5/d3bb205c) and discover uses the note_tasks grammar rather than the cached Tasks parser, so it needs a new populating-writer design decision beyond the epic's migrations.

## Notes

[2026-12-03T08:46:39Z · bob-cli-t1.land] Resolved by epic bob-cli-t1 phase t1.6 (c8974a5f). capture_dependency_tasks::discover now reads the dependency-task-facts vault_cache namespace. capture-complete populates it as a writable reader; guarded bob __complete only reads it. Test dependency_task_facts_are_warm_equivalent_and_binary_scoped proves warm==cold==BOB_NO_CACHE output, one cold parse and zero warm parses, and other-binary invalidation. vault-cache.md records sl as resolved. Athena release A/B from t1.6: & 229->124 ms, * 354->94 ms, ~ 370->132 ms p50, with identical bytes. Verified by the bob-cli-t1 land agent at 5498b5f0.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sl: Cache task-link completion's dependency-task discovery instead of rescanning every note [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.7b.cld][1] | Find existing capture latency work to cite and avoid duplicating in perf research | 1 |
| read-by | [agent:research.7b.final][2] | Consolidating capture panel performance research; verifying cited beads on task-link discovery caching and Obsidian latency epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7b.cld/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7b.final/README.md

<!-- sase:referenced-by:end -->
