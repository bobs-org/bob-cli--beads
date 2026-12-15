# Bead: bob-cli-tk.1 — bob-cli: Go To back on \`/\` and \`//\`, item-start \`.\` types \`#\`, close epic bob-cli-sz

[Bead Pages](../README.md) / [bob-cli-tk](README.md) / bob-cli-tk.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jd](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jd.md) · **Assignee:** `bob-cli-tk.1` · **Size:** medium
**Created:** 2026-12-03 06:42:52 EST · **Closed:** 2026-12-03 09:22:13 EST
**Plan:** [202612/slash\_goto\_dot\_hash\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md)

## Description

bob_grammar: restore grammar-41 Go To claims and descriptors, route the item-start `#` alias through `.` and retire the item-start `@`, update tips, help, docs, search smoke, bench draft, tests, and glossary memory, then close bob-cli-sz.2 and bob-cli-sz as superseded.

## Notes

[2026-12-03T11:47:42Z · bob-cli-tk.1] bob-mac-capture origin/master contains fde82116 (feat(mac-capture)!: open Go To with backslash, double backslash types literal), so the sz.2 Mac change did land after the epic plan was written. The mac_capture phase must revert its backslash-specific behavior as the plan directs.

[2026-12-03T12:29:46Z · bob-cli-tk.1] PROPOSED FOLLOW-UP: Triage closure of superseded bob-cli-sz.2 and bob-cli-sz — the plan requests those closures, but this run may close only bob-cli-tk.1; the bob-cli-tk land agent should close them after verifying the reversal.

[2026-12-03T14:20:13Z · bob-cli-tk.1] PROPOSED FOLLOW-UP: complete-slash misses the 100 ms picker-first-open budget on athena — release p95 143.5 ms after vs 146.9 ms on base 1b566fd6 (603 rows, 257 KB), so it predates this phase and is unchanged by it; owned by the capture-latency lineage (bob-cli-t1). bench_capture also cannot A/B complete-slash across grammar 42/43 because the binaries pick different Go To drafts, so it was run per binary.

[2026-12-03T14:20:18Z · bob-cli-tk.1] PROPOSED FOLLOW-UP: just lint fails only on three clippy::collapsible_if errors in src/native/capture/pomodoro_close.rs and src/native/capture_language/clip_placement.rs (files untouched here; from 07aef50c), already tracked by bob-cli-tf. With only that lint allowed, clippy passes on every target.

[2026-12-03T14:20:23Z · bob-cli-tk.1] PROPOSED FOLLOW-UP: plan step 13 is still owed to the bob-cli-tk land agent — triage every PROPOSED FOLLOW-UP / DISCOVERED ISSUE note on bob-cli-sz and its phases (notes #5/#7, the test_capture_token_coverage regression, are now fixed by this phase's restored /<query> and //<query> search-smoke cases), close bob-cli-sz.2 and bob-cli-sz with -R superseded after checking epic-symbols bob-cli-sz. Per note #1, the sz.2 Mac commit fde82116 did land, so the sz.2 close note must say so instead of 'never landed', and the mac_capture phase reverts its backslash behavior. The bob-cli-t0 status note is done.

[2026-12-03T14:22:13Z · bob-cli-tk.1] Grammar 43 implemented on master 1b566fd6 (restored the earlier tk.1 run's lost diff, then completed it): whole-draft /query and //query are Go To again (scope_token '/' with action_continuation_keys ['/'] on exactly '/'; '//' with trigger_removal_range leaving '/'), \query and \\query are prose/escaped capture, item-start '.' types '#' with alias {id: hash_item_start, key: '.'}, route_item_start is gone, tip CANDIDATES '#' -> ['/', '.']. Also reverted sz.1 hunks the earlier diff missed (record.rs region classifier still tested '\', candidates.rs, item.rs, tests caret_goto.rs and complete_block_id.rs, json-outputs.md grammar). Verified: acceptance probes ('.' -> '#', '/' and '\' unchanged, 'Buy milk /' -> '#', 'Buy milk .' -> '@', 'Buy milk \' -> '%', /fix T3, //cash T4, \fix plans a task, '#' tips ['.'] at item start and ['/'] mid-line, '@' no tip); just fmt, just docs-check, test_capture_token_coverage.py, test_bench_capture.py, full just test (exit 0). just lint fails only on the pre-existing bob-cli-tf collapsible_if sites; with that lint allowed clippy is clean. Bench (athena release, isolated build dirs, 60 runs each order) p95 base->new: parse-plain 7.4->8.2 / 7.6->7.2 ms, complete-hash 11.3->11.0 / 10.9->11.1 ms, rewrite-alias 6.0->5.8 / 5.8->5.5 ms; complete-slash per binary 146.9->143.5 ms (pre-existing budget miss, follow-up noted). Glossary strands capture-alias, capture-panel, capture updated per memory_glossary; memory republished. bob-cli-t0 status note added. Old-epic closure left to the land agent (see notes).

## Dependencies

- **Blocks:** [bob-cli-tk.2](bob-cli-tk.2.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tk.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.1/README.md) | [bob-cli-tk.1](bob-cli-tk.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2cd09bf`](https://github.com/bobs-org/bob-cli/commit/2cd09bffc48ded14bdcef9a0a3e44195ce8c0846) | feat(capture)!: return Go To to slash and type # from an item-start dot | [bob-cli-tk.1](bob-cli-tk.1.md) | 2026-12-03 09:23:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tk.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-tk.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md

<!-- sase:referenced-by:end -->
