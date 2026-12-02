# Bead: bob-cli-s9.16.1 — Dependency gestures and incremental freshness

[Bead Pages](../README.md) / [bob-cli-s9.16](bob-cli-s9.16.md) / bob-cli-s9.16.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.16](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.md) · **Assignee:** `bob-cli-s9.16.1.land`
**Created:** 2026-12-01 16:45:27 EST
**Plan:** [202612/dependency\_gestures\_incremental\_freshness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/dependency_gestures_incremental_freshness.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md

<!-- sase:links:end -->

## Description

Dependency gestures read warm candidate notes safely, and freshness recomputes affected notes while preserving all gesture outcomes and review semantics.

## Notes

[2026-12-02T05:01:24Z · bob-cli-s9.16.1.land] LAND AUDIT (bob-cli-s9.16.1.land, bob-plugins 7f8543e7). Verified: all six phases closed; epic commits 362aa667, 94fb0947, 03c68bbe (baseline), 2381330d (twins), 4e45d0c5 (freshness), ddcd116b (nav), ecefecbd and 4f3e79eb (cycler), 7f8543e7 (evidence test), plus 5c73a03d (an s9.15.1.8 bundle refresh of the cycler code). The nav 089 and cycler 095 twins are byte-identical; build:check is current; touched fragments are at most 1000 lines; 163/163 targeted tests pass (reader, twins, nav warm integration, cycler dependencies and successor wiring, freshness incremental, benchmark smoke, stage performance). The nav reader keeps note text, but Obsidian's TFile cache (Vault.cachedRead WeakMap, 64 KB per-file limit) already holds the same string, so it is not a second prose copy. INTEGRATION: post-start bob-plugins commits (572e8336, 05cb6f08, 98c03eb4, e02ab2a0, 2cceb14b, s9.14 and s9.15 perf work) added no whole-vault scans; the 8 readDependencyRecoveryVaultContents callers are unchanged; the new relation code reads exact per-path disk bytes for Undo, which correctly must not use the warm reader. bob-cli commits since start do not touch the plugin reader (bob-cli-sl is Rust completion, not this reader). A/B ATTRIBUTION: the steady drop from ledger-tools (32.0 s to 21.1 s) and the rise in unknown (19.4 s to 30.6 s) match the concurrent s9.15 editor-extension commits 22c3cf62 and d9f08fb5 between 03c68bbe and the final SHA. The profiler cannot attribute those extensions (it reports editorExtensions and viewPluginFactory instrumentation incomplete), and total steady CPU changed only +2%. The first-use regression (+718 ms) matches the plan-accepted first full content pass: synthetic navigation firstAccess went from 123 ms to 181 ms. REMAINING EPIC WORK, planned as a tale: (1) cycler readSuccessorColdDocuments now detours through ensureContentInventory({includeContents:true}) even though it only runs after buildSuccessorPool's inventory failed. The detour re-reads and re-parses every note and yields per batch, and when incomplete it falls through to a third full read. The synthetic cold scan went from 0.95 ms to 170 ms median. (2) The benchmark's cycler rows measure only that cold fallback, so the cycler's warm read count was never shown, and the cycler phase's required test:perf read-count and concurrency assertions are missing. (3) The benchmark's oneNoteChanges edits the stub store without any vault modify event, so readers are never invalidated. The pinned navigation oneNoteChanges bodyReads 0 is that artifact; one changed note should cost one read. (4) Cycler consumers fall to the full legacy scan on a superseded pass, while navigation retries once. FOLLOW-UP TRIAGE: the codemirror MODULE_NOT_FOUND failures (s9.16.1.1 #2, s9.16.1.2 #1-2, s9.16.1.3 #1-2) share one cause, 33b4bfe1 devDependencies with no npm ci, recorded as a DISCOVERED ISSUE on bob-cli-s9.15.1. The obsidian-perf Markdown table blank line (s9.16.1.1 #4, from s9.13.1.1) and the validation.md 8000-word budget warning (s9.16.1.6 #2, second half) are DISCOVERED ISSUE notes on bob-cli-s9. The bob-cli glossary docs-gen drift (s9.16.1.6 #2) comes from e8349148 (bob-cli-sd.10) and is a DISCOVERED ISSUE note on bob-cli-sd. The ranker CPU-clock flake (s9.16.1.5 #1) got a +1 on bob-cli-3w. No new task beads were created.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.16.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.land.md) | [bob-cli-s9.16.1](bob-cli-s9.16.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7af8173`](https://github.com/bobs-org/bob-plugins/commit/7af8173983bd7920f33e4f014d76b8cf8e0962ca) | fix(cycler): preserve warm discovery after superseded scans | [bob-cli-s9.16.1](bob-cli-s9.16.1.md) | 2026-12-02 00:20:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.16.1.2][1] | Need parent epic scope and decisions for candidates phase | 1 |
| read-by | [agent:bob-cli-s9.16.1.3][2] | Need epic context for navigation phase | 1 |
| read-by | [agent:bob-cli-s9.16.1.4--6][3] | Verify the parent epic remains open after phase close | 2 |
| read-by | [agent:bob-cli-s9.16.1.5][4] | Need epic DECISIONS and phase graph for freshness work | 1 |
| read-by | [agent:bob-cli-s9.16.1.6--1][5] | Confirm parent epic stayed open after phase close | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.4.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.6.md

<!-- sase:referenced-by:end -->
