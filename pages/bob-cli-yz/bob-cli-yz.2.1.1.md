# Bead: bob-cli-yz.2.1.1 — TaskTagCatalog and its plumbing, with no behavior change

[Bead Pages](../README.md) / [bob-cli-yz.2.1](bob-cli-yz.2.1.md) / bob-cli-yz.2.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.2.md) · **Assignee:** `bob-cli-yz.2.1.1` · **Size:** medium
**Created:** 2026-12-15 11:05:37 EST · **Closed:** 2026-12-15 11:52:45 EST
**Plan:** [202612/percent\_o\_grammar\_50.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_grammar_50.md)

## Description

catalog-plumbing: refactor(capture), grammar stays 49. Add TaskTagCatalog (six-tag built-in default, case-insensitive lookup, near names, Bob-owned blocklist with owners, name rule), thread it through CaptureParseOptions/EditorParseOptions and the capture-parse, capture, capture-complete, and capture-rewrite entry points, and move task_tag_policy and the line layer onto catalog entries. Byte-identical output; bench before and after.

## Notes

[2026-12-15T16:50:41Z · bob-cli-yz.2.1.1] PROPOSED FOLLOW-UP: bob-cli-yz.3 must swap the capture.tags loader into six construction lines, not four — capture_parse.rs, capture/plan.rs (strict + dry run), capture_complete/engine.rs, capture_complete/directives.rs (directive request AND snooze_refusal), and capture_rewrite.rs all call TaskTagCatalog::builtin(); capture_related/draft.rs loads route_scopes but leaves task_tags None (built-in) — decide whether capture-related should read the loaded catalog too (no effect today: task-tag spans do not feed related matching).

[2026-12-15T16:50:48Z · bob-cli-yz.2.1.1] PROPOSED FOLLOW-UP: pre-existing rustc warning in lib tests — src/native/records/render.rs:3583 `front.clone()` on a reference does nothing (noop_method_call); not touched by this phase, harmless to just check, one-line fix.

[2026-12-15T16:51:18Z · bob-cli-yz.2.1.1] VERIFIED: just check exit 0 (fmt, gated clippy, full workspace tests; the albums::prose_rules proptest seed did not reproduce). No .rs test expectation changed; only new TaskTagCatalog unit tests plus mechanical task_tags/catalog args. capture-parse, capture --dry-run, capture-complete, and capture-rewrite JSON for 23 %o/%a drafts + 7 completion/rewrite probes (166 outputs, agent and human env) byte-identical base cb3b647af vs change, run back-to-back on release builds. bench_capture A/B p50 base→change: parse-plain 7.5→7.5ms, parse-typed 10.1→10.0, complete-hash 11.8→11.8, rewrite-alias 5.5→5.4, dry-run-plain 12.0→12.2, dry-run-typed 23.5→22.7 (noise). epic-symbols: none.

[2026-12-15T16:52:45Z · bob-cli-yz.2.1.1] Closed by explicit `sase stitch create -B close` after create_commit landed 4f3a34d05 ("refactor(capture): thread a TaskTagCatalog through capture parse, completion, rewrite, and the splice"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-yz.2.1.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-yz.2.1.2](bob-cli-yz.2.1.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.1/README.md) | [bob-cli-yz.2.1.1](bob-cli-yz.2.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4f3a34d`](https://github.com/bobs-org/bob-cli/commit/4f3a34d055fe787eb26eecaeb090a441ee716b02) | refactor(capture): thread a TaskTagCatalog through capture parse, completion, rewrite, and the splice | [bob-cli-yz.2.1.1](bob-cli-yz.2.1.1.md) | 2026-12-15 11:52:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-yz.2.1.2][2] | See how the sibling phase recorded its close note | 1 |
| read-by | [agent:bob-cli-yz.2.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md

<!-- sase:referenced-by:end -->
