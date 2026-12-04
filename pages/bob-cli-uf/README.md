# Bead: bob-cli-uf — Restore . → @ and \\ → # at an empty capture-item start

[Bead Pages](../README.md) / bob-cli-uf

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.68.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.68.final.w0.md) · **Assignee:** `bob-cli-uf.land`
**Created:** 2026-12-04 12:46:06 EST · **Closed:** 2026-12-04 15:44:20 EST
**Plan:** [202612/item\_start\_alias\_restore.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/item_start_alias_restore.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/item_start_alias_restore.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/item_start_alias_restore.md

<!-- sase:links:end -->

## Description

At an empty capture-item start, `.` types `@` and `\` types `#` again, while `/` and `//` stay whole-draft Go To and every mid-line alias is unchanged, in bob-cli and in Bob Mac Capture's docs, tests, and escapes.

## Notes

[2026-12-04T19:49:29Z · bob-cli-uf.land] LANDING AUDIT / FOLLOW-UP TRIAGE: Read the epic (no pre-existing notes), both children and every note, the approved plan, its governing decisions, and implementation commits bob-cli b6c3fdbb and bob-mac-capture 36ddf4e. Verified strict empty-line item guards, completion-gated aliases, reverse tips, literal/other-alias boundaries, grammar/schema stability, the authorized glossary-only edit, Ctrl+[ restoration, echoed-key compatibility, and reset placement before tip eligibility/forward-hit recording. Git fetch and logs in both repositories found no unrelated commits since the first epic commits or since epic creation, so no current integration conflict. Exact-SHA Mac CI 47402817333 for 36ddf4ed2102bfacf10700a7c8ed85faeb1d02cc is successful (macOS 26 SwiftPM: lint/build/test/bundle/signature/launch/install). epic-symbols is empty; symvision is absent from both justfiles. Parent link is null. The required successor note was added to superseded bob-cli-ud without reopening it.

Every PROPOSED FOLLOW-UP outcome: bob-cli-uf.1 note #1 (0.16s pristine release build byte-identical to changed binary) -> new large bug bob-cli-ug, marked ready, with proposing bead attached. No duplicate after typed/all-type searches and the one-week sweep; no causally related active epic found. Build/cache attribution remains unconfirmed, and landing did not independently reproduce it. This is external infrastructure work, not a condition for closing uf. bob-cli-uf.2 has no proposed follow-up. No proposals declined.

REMAINING EPIC WORK: Mac docs/typing-tips.md still has a false '43 or newer | older' row claiming dot becomes # even though restored Bob remains grammar 43. The original persisted fluent-ledger acceptance is only covered as separate old-JSON decode and in-memory reset tests; add a focused store persistence/reset regression. b6c3fdbb records p50 but lacks the original plan's p95 benchmark table; recover or rerun trustworthy isolated-binary A/B evidence. Scoped these items and the entire epic closeout into a medium tale, sase_plan_item_start_alias_landing.md, validated with zero warnings. The epic stays open until that tale completes the explicit close/symvision-if-available/plan-status steps; no own-commit SHA or post-push CI prerequisite for closeout.

[2026-12-04T19:55:28Z · bob-cli-uf.land] LANDING VERIFICATION: just check via sase tool run check completed successfully on unchanged bob-cli b6c3fdbb (ToolRun b13f02ffb52835d9c8f2616b7b916c91, exit 0, 648.740 s). Formatting, Clippy, and the full check test suite passed. No check-full run. The validated medium remainder tale has been staged through sase plan propose; its coder must complete the documented documentation/persisted-ledger/p95 evidence gaps and then close this epic and mark the original plan done.

[2026-12-04T20:19:06Z · bob-cli-uf.land] REMAINDER P50/P95: Isolated athena release builds of 2448cc67 vs b6c3fdbb, wrapper/sccache bypassed, distinct CARGO_TARGET_DIR. Warm-up 3, measured 30, vault /home/bryan/bob. Binaries differ: base sha256 16ab65d08fcec5c67ad604883c9eefac8b308660c2a7482e87cd968ca21788d8 inode 26376147; changed sha256 35c93ee999b8db857c40c0d12191b2532989ca00999f5a83120e1914d9030fb4 inode 26376148. Mapping asserts: base `.`->`#` hash_item_start, changed `.`->`@` route_item_start, base `\`->`@` route_item_start, changed `\`->`#` hash_item_start.

| Lane | Order | base p50 | changed p50 | Δ p50 | base p95 | changed p95 | Δ p95 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| rewrite-alias `.` | AB | 5.106 | 5.070 | −0.7% | 6.091 | 6.413 | +5.3% |
| rewrite-alias `.` | BA | 5.133 | 5.177 | +0.9% | 5.618 | 6.029 | +7.3% |
| parse-plain | AB | 6.702 | 6.639 | −0.9% | 8.290 | 7.505 | −9.5% |
| parse-plain | BA | 6.808 | 6.677 | −1.9% | 7.844 | 7.532 | −4.0% |
| item-start `\` | AB | 5.001 | 4.812 | −3.8% | 6.829 | 9.359 | +37.0%* |
| item-start `\` rerun | AB | 5.190 | 4.878 | −6.0% | 7.075 | 7.565 | +6.9% |
| item-start `\` rerun | BA | 4.970 | 5.035 | +1.3% | 7.301 | 6.535 | −10.5% |

*First `\` p95 was two spawn-jitter samples (9.359, 9.797); the rest of that changed distribution was faster than base. Both-order reruns stay under 20%, so this is not a reproducible >20% regression. Athena timings are floors. Artifacts: file:explicit:54ce94c3376c66376137a65e (table), file:explicit:d88f515f748432f88d56a4a7 (AB/BA JSON), file:explicit:0c4139a63f87a31dfe82fb14 (backslash rerun).

[2026-12-04T20:44:20Z · bob-cli-uf.land] Remainder landing complete. Source and decisions: prepend_guard=strict and tip_reset=reset remain in force; grammar 43 and JSON shape unchanged; no Cargo.toml/CHANGELOG/`!`; no memory edits. Implementation commits bob-cli b6c3fdbb and bob-mac-capture 36ddf4e still match origin/master with no post-epic drift. Mac remainder: docs/typing-tips.md now names behavioral eras instead of claiming grammar 43 maps `.` to `#`; persisted AliasTipLedgerStore tests cover missing-key and recorded-old-key fluent moved lessons through load/observe/reload, weekly history and unrelated fluent `route_after_text` unchanged, same-key observe after recordHit does not reset. just docs-check passed in both repos; just portable-check 3084 tests 0 failures; macos-ci-check snapshot c0fde5d24581bbd6f04fc0ad5b7434ecd9c299ae run 47416747331 succeeded (macOS 26 SwiftPM lint/build/test/bundle/signature/launch/install). Reused lander ToolRun b13f02ffb52835d9c8f2616b7b916c91 for unchanged bob-cli b6c3fdbb. Isolated p50/p95 evidence on athena (30 runs / 3 warmup) shows no reproducible >20% regression; first `\` p95 spike was two spawn-jitter samples and both-order reruns stayed under 20% (file:explicit:54ce94c3376c66376137a65e, file:explicit:d88f515f748432f88d56a4a7, file:explicit:0c4139a63f87a31dfe82fb14). bob-cli-uf.1 follow-up remains ready as large bug bob-cli-ug; this close does not wait on it. Successor note on superseded bob-cli-ud is present. epic-symbols empty; just symvision unavailable in both justfiles. Parent link remains null.

## References

- file:explicit:54ce94c3376c66376137a65e
- file:explicit:d88f515f748432f88d56a4a7
- file:explicit:0c4139a63f87a31dfe82fb14

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-uf.1](bob-cli-uf.1.md) | bob-cli: item-start . types @ and \\ types # | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [bob-cli-uf.2](bob-cli-uf.2.md) | Mac Capture: make the restored item-start aliases the default | ✓ closed | medium | 2026-12-04 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uf: Restore . → @ and \\ → # at an empty capture-item start [closed]"]
    n1["bob-cli-uf.1: bob-cli: item-start . types @ and \\ types # [closed]"]
    n2["bob-cli-uf.2: Mac Capture: make the restored item-start aliases the default [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uf.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uf.1/README.md) | [bob-cli-uf.1](bob-cli-uf.1.md) | 1 |
| [bbugyi200.athena.bob-cli-uf.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uf.2.md) | [bob-cli-uf.2](bob-cli-uf.2.md) | 1 |
| [bbugyi200.athena.bob-cli-uf.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uf.land.md) | [bob-cli-uf](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b6c3fdb`](https://github.com/bobs-org/bob-cli/commit/b6c3fdbb303fc5b1d06f8ed4f2fe692b3a82c5c4) | feat(capture): type @ from an item-start dot and # from an item-start backslash | [bob-cli-uf.1](bob-cli-uf.1.md) | 2026-12-04 13:26:46 EST |
| bob-mac-capture | [`bob-mac-capture@36ddf4e`](https://github.com/bobs-org/bob-mac-capture/commit/36ddf4ed2102bfacf10700a7c8ed85faeb1d02cc) | feat(mac-capture): document and test item-start . for @ and \\ for # | [bob-cli-uf.2](bob-cli-uf.2.md) | 2026-12-04 13:55:09 EST |
| bob-mac-capture | [`bob-mac-capture@b5578e7`](https://github.com/bobs-org/bob-mac-capture/commit/b5578e7fef9a53b0392ff00cadfb3e38575cf075) | test(mac-capture): persist moved-lesson reset and name alias eras | [bob-cli-uf](README.md) | 2026-12-04 15:46:08 EST |
| bob-cli--plans | [`bob-cli--plans@904f38d`](https://github.com/bobs-org/bob-cli--plans/commit/904f38d1a695a5dd14e3b5894a4e3e8ad9922d96) | chore(plans): mark item-start alias restore and landing plans done | [bob-cli-uf](README.md) | 2026-12-04 15:46:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uf.1][1] | epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uf.1/README.md

<!-- sase:referenced-by:end -->
