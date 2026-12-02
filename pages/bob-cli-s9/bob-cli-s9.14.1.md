# Bead: bob-cli-s9.14.1 — Reduce plugin startup and background work

[Bead Pages](../README.md) / [bob-cli-s9.14](bob-cli-s9.14.md) / bob-cli-s9.14.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.land`
**Created:** 2026-12-01 16:48:40 EST · **Closed:** 2026-12-02 04:50:47 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/plugin_background.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md

<!-- sase:links:end -->

## Description

Bob plugins share config reads and minute ticks, batch relation scans and burst refreshes, and preserve immediate edits and midnight catch-up with measured lower background cost.

## Notes

[2026-12-02T04:46:39Z · bob-cli-s9.14.1.1--b] REKEYED PROPOSED FOLLOW-UP from bob-cli-s9.14.1.1 note #1 to this still-open epic for land-agent triage: make the dependency-picker gesture smoke deterministic while offline, or provide a local fixture response. The phase note reports two independent post-hotkey runs failing only at dependency-picker-open because the picker remains on app://obsidian.md/index.html after net::ERR_INTERNET_DISCONNECTED. Original evidence refs preserved on the phase note: file:monitor-retained-log:pz4tk12544bk and file:monitor-retained-log:5ce3y1y4m5sw.

[2026-12-02T09:26:34Z · bob-cli-s9.14.1.land] LAND FOLLOW-UP TRIAGE (bob-cli-s9.14.1 land agent): (1) Offline dependency-picker gesture smoke (bob-cli-s9.14.1.1 note #1, re-keyed as epic note #1): DECLINED as superseded. bob-plugins 03c68bbe (bob-cli-s9.16.1.1) found the real cause: the isolated profile wrote an empty Bob config, so the Depends on picker refused to open. It fixed the profiler gesture, and s9.16.1.1 recorded passing dependency_edit runs (n=10). The net::ERR_INTERNET_DISCONNECTED reading was a misattribution. (2) bob-cli docs-check glossary.md drift (.3 note #1, .5 note #1 second half, .7 note #2): DECLINED, no longer reproduces. 'uv run --project tools/docs bob-docs gen' on bob-cli 8bfc5d21 leaves a clean tree. (3) npm test missing @codemirror/state (.5 note #1 first half): DECLINED as environment-only. Both @codemirror packages are declared in bob-plugins package.json, a fresh checkout needs npm install, and .6/.7 recorded green npm test after install (the s9.16.1 lineage already tracked it). (4) Isolated and deployed smoke:obsidian 'owned Obsidian process exited' (.7 note #3): DECLINED, no longer reproduces. On a6fad5cd, 'xvfb-run -a node scripts/obsidian-startup-smoke.cjs -e /snap/bin/obsidian' PASSes with both a short and the inherited 76-char TMPDIR (layout-ready ~330 ms, 0 exceptions), and '--deployed-vault ~/bob' PASSes (deployed vault checked). This is not the bob-cli-np TMPDIR class, so no +1. (5) Idle longTaskCount 10->27 (.7 note #4): attribution is open because the matched window spans sibling s9.15/s9.16 commits. Recorded as a DISCOVERED ISSUE on active parent epic bob-cli-s9 (acceptance phase bob-cli-s9.18 reruns the Obsidian harness), with the burst-coordinator flush hypothesis and the intermediate-build attribution command.

[2026-12-02T09:50:47Z · bob-cli-s9.14.1.land] Landing verified. All seven phases' commits are on bob-plugins master: 88bae8e1, e1922019, 5a425242, 33490e2e, 0b56e743, 85c49bff, ad97cd12, 68ff92c7, 56117a70, e29f61e4, a6fad5cd. Generated bundles current (build:check). Epic suites 65/65 at a6fad5cd (shared config, relation index, minute ticker, status chip, burst refresh). Config-read source audit enforced in the shared-config test. test:unit registers the five suites; test:perf registers the background CPU budget. Remaining setInterval sites: shared ticker, conditional 5s Tasks fallback, command-mode tail and status-chip polls, headless-fallback ribbon path. Matched 5+5 evidence: file:explicit:d8a6346ebaffed387b073e68 and file:explicit:0559841eb81f2f1827dc1de1. idleCpu:bob-ledger-tools fell 40.22%; idleCpu:bob-command-mode fell to 0. Integration: post-epic bob-plugins 7af81739 and b39442f3 add no config reads, timers, or refresh lanes; bob-cli window is capture work with no plugin-background overlap. Isolated and deployed startup smoke passed at a6fad5cd.

Landing tale plan:202612/s9_14_1_landing_background_fixes.md on the uncommitted bob-plugins tree at HEAD a6fad5cd: (1) scheduleLiveWidgetRefresh fans out via schedulePlanBlockRerender so freshness memo review and midnight refreshFreshnessForRollover repaint plan blocks; (2) restore catch-up only when hidden since last tick, no tick yet, overdue (>= MINUTE_TICK_MS), or local day changed; 1s visibility+focus dedup kept; interval restarted after a running restoration catch-up; (3) extracted lifecycleMinuteTick; midnight regression drives real subscribers via visibility/focus events (period notes, Today cache, snooze, freshness). Gates: npm run build, npm test (unit 11032 pass / 0 fail; perf 44/44), npm run validate, bob plugins sync (bob-ledger-tools copied main.js +124 -76), isolated smoke PASS (layout-ready 345 ms, heap 61 MiB, 0 exceptions), deployed-vault smoke PASS (layout-ready 335 ms, heap 61 MiB, 0 exceptions, vault /home/bryan/bob). Fragments remain <=1000 lines. sase bead epic-symbols bob-cli-s9.14.1: no --epic-symbol entries. just symvision: bob-cli justfile has no such recipe; no Python public symbols added. Follow-ups already triaged on note #2; idle longTaskCount DISCOVERED ISSUE remains on bob-cli-s9 for bob-cli-s9.18. Did not close bob-cli-s9 or bob-cli-s9.18.

## References

- file:explicit:d8a6346ebaffed387b073e68
- file:explicit:0559841eb81f2f1827dc1de1

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.land.md) | [bob-cli-s9.14.1](bob-cli-s9.14.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cc25d83`](https://github.com/bobs-org/bob-plugins/commit/cc25d8315cdd22ea48503fb2da26bdff72603f37) | fix(bob-ledger-tools): repaint plan blocks and catch up midnight ticks | [bob-cli-s9.14.1](bob-cli-s9.14.1.md) | 2026-12-02 04:53:26 EST |
| bob-cli--plans | [`bob-cli--plans@c049c40`](https://github.com/bobs-org/bob-cli--plans/commit/c049c40a83bf34cf85c29b1f7a64c3f96694cd2f) | chore(plans): mark plugin-background epic and landing tale done | [bob-cli-s9.14.1](bob-cli-s9.14.1.md) | 2026-12-02 04:54:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.14.1.2][1] | Need parent epic scope and prior notes | 1 |
| read-by | [agent:bob-cli-s9.14.1.4][2] | parent epic scope for phase work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.4/README.md

<!-- sase:referenced-by:end -->
