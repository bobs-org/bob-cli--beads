# Bead: bob-cli-x2.4 — bob-cli capture surfaces sign record notes

[Bead Pages](../README.md) / [bob-cli-x2](README.md) / bob-cli-x2.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.91.plan` · **Assignee:** `bob-cli-x2.4` · **Size:** medium
**Created:** 2026-12-11 11:58:27 EST · **Closed:** 2026-12-11 14:37:42 EST
**Plan:** [202612/agent\_signed\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md)

## Description

cli-capture: resolve the signer once per capture invocation, and only when record intents exist. Thread it through the capture commit, dry-run, parse, and complete record planners so preview bytes equal commit bytes. Add the additive capture JSON field, update capture docs, and bench the record-touching keystroke lanes before and after.

## Notes

[2026-12-11T19:37:11Z · bob-cli-x2.4] BENCH (apollo, live ~/bob vault read-only, local-install builds of f3b20fdc vs this change, config = live config + agent.name_env [SASE_AGENT_NAME, AI_AGENT] with SASE_AGENT_NAME set so the signing path runs). scripts/dev/bench_capture A/B, r=15 w=3, p50/p95 ms base→new: parse-plain 11.2/15.8→11.1/12.1; parse-typed 36.2/39.0→36.2/54.2 (single-run p95 outlier, p50 flat); dry-run-plain 17.7/24.1→18.2/22.6; dry-run-typed 44.9/58.7→42.2/55.5; complete-record-ref 13.8/17.0→12.9/17.8 (rerun r=21 reversed: 13.1/15.0→13.8/17.9); rewrite-record-comma 8.9/11.4→9.1/11.6; complete-record-wikilink-note 1090/1163→1164/1251 (+7-9% in both binary orders, but strace shows byte-identical openat traces for both binaries on this lane, incl. the same 5 config opens, so the new code never runs there; layout noise on a ~1.1 s vault-scan lane that is over budget on base). The bench has no record parse/dry-run lanes, so interleaved A/B with private per-binary caches, r=31, draft "@adventures/barnes_and_noble\n- note via bench": parse-record-update 15.1/18.3→15.5/18.6; parse-record-create 15.2/20.4→15.8/20.1; dry-run-record-update 21.1/25.6→21.8/26.2 (+1 config open, 15→16; signed bytes in note_files, vault untouched). No lane >20%; added cost is one small config read per record request.

[2026-12-11T19:37:18Z · bob-cli-x2.4] cli-capture done: signer resolves lazily via new request-scoped agent_signature::resolve_agent_for_request (one config read per bob capture / capture-parse / capture-complete request, incl. pull-in replans; cache cleared by RequestScope) and is memoized on CaptureRecordContext (resolve_agent/note_signed/signed_agent). Commit + dry-run planners (capture/record_note.rs) and parse/complete planner (capture_record.rs resolve_record_intents_with_catalog, which capture_complete/records.rs reaches) pass agent into RecordCreateRequest/PlanUpdateRequest, so dry-run bytes == commit bytes. Shared records::notes_take_signature mirrors the renderer (records CLI notes_were_signed now reuses it). Capture JSON gains additive top-level agent {name, source} only when a bullet was signed; DEVIATION FROM PLAN WORDING: it is omitted rather than serialized as null when unsigned, following CaptureResult skip-if-empty convention so unconfigured/unsigned capture JSON (incl. full-JSON fixtures like tests/fixtures/note_pull) stays byte-identical; decoders read absent as null. agent_config_invalid/agent_name_invalid join capture warnings as structured {code,message}; human runs print one dim "🤖 signed as NAME (VAR)" stderr line. Docs: capture.md record notes, records.md Agent-signed notes, configuration/json-outputs/vault-format references. Mounted docs/reference/mac-capture/capture-previews.md left alone (owned by bob-mac-capture, updated in x2.2). Verified: cargo fmt + full clippy gate clean; lib 9541 passed (1 fail), cli 4909 passed (2 fail), all other test binaries green; 4 new lib tests (capture::tests::agent_signature: counter guard non-record draft loads agent config 0x, two-record batch + replan 1x, unsigned bytes, request cache) and 6 new cli tests (capture::record: signed preview == commit with +stem expansion, nested + #Section children unsigned; unset var == unconfigured bytes; two-record batch one stderr line one name; canonical leads verbatim; invalid name warns without value; task draft no agent); all 80 capture::record pass. bob-docs build --strict and offline links with fragments pass.

[2026-12-11T19:37:25Z · bob-cli-x2.4] PROPOSED FOLLOW-UP: just check stays red on the clean base f3b20fdc from three book-birth tests (lib native::highlights_ref::tests::book_birth::missing_books_note_births_a_project_and_is_byte_stable; cli highlights::book_state::progress_moves_state_and_the_current_chapter and highlights::scan_integration::v2_two_births_share_one_parent_and_settle); verified identical failures with this change stashed — already tracked by bob-cli-x3

[2026-12-11T19:37:31Z · bob-cli-x2.4] PROPOSED FOLLOW-UP: just docs-check lint fails on the clean base on reference word budgets (configuration.md 6112, json-outputs.md 6043, vault-format.md 6041 vs cap 6000); this phase adds 1/16/1 words (6113/6059/6042) for the capture agent field, no new error kinds — tracked by bob-cli-s2 (json-outputs) and noted on bob-cli-x2.3

[2026-12-11T19:37:42Z · bob-cli-x2.4] Capture create/update, dry-run, parse, and complete sign dated record notes with one request-scoped signer; dry-run bytes == commit bytes; additive capture JSON agent (omitted when unsigned) + agent_* warnings + one stderr line; docs updated. fmt/clippy clean; all tests green except 3 book-birth failures identical on clean base (bob-cli-x3); 10 new tests pass; docs strict build + links pass (word-budget lint red pre-existing, bob-cli-s2). Bench: no lane >20% (numbers in notes).

## Dependencies

- **Depends on:** [bob-cli-x2.3](bob-cli-x2.3.md) ✓ · ⧖ 2026-12-11
- **Blocks:** [bob-cli-x2.5](bob-cli-x2.5.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x2.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.4/README.md) | [bob-cli-x2.4](bob-cli-x2.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f969bc3`](https://github.com/bobs-org/bob-cli/commit/f969bc3bacb68f113b571a1608542a125d6f7930) | feat(capture): sign record notes with the configured agent name | [bob-cli-x2.4](bob-cli-x2.4.md) | 2026-12-11 14:38:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x2.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-x2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.land/README.md

<!-- sase:referenced-by:end -->
