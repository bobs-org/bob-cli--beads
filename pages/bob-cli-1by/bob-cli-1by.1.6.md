# Bead: bob-cli-1by.1.6 — Capture keeps @auto for waiting tasks

[Bead Pages](../README.md) / [bob-cli-1by.1](bob-cli-1by.1.md) / bob-cli-1by.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.plan.md) · **Assignee:** `bob-cli-1by.1.6` · **Size:** medium
**Created:** 2027-01-01 18:56:57 EST · **Closed:** 2027-01-02 05:52:51 EST
**Plan:** [202701/waiting\_agents\_pick\_late.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202701/waiting_agents_pick_late.md)

## Description

write: make `bob capture` save `sase @auto` for tasks that cannot start yet, behind a switch that is off by default, within the preview's latency budget.

## Notes

[2027-01-02T10:52:14Z · bob-cli-1by.1.6] PROPOSED FOLLOW-UP: the MACHINE menu ignores agents.capacity_pacing_waits — the `auto` row of `bob capture-complete` (src/native/capture_complete/machines.rs, `auto_row`/`earlier_agents`) still says "picks apollo · 40% free" for an agent that cannot start yet, and counts earlier waiting agents of the draft as one unit each. The preview and the save are right; only the menu row can disagree with them.

[2027-01-02T10:52:31Z · bob-cli-1by.1.6] PROPOSED FOLLOW-UP: time the held preview on the Mac before the switch goes on — no Mac build of this change existed, so only apollo was measured. Phase turn-on can run `scripts/dev/bench_capture --note-vault 45 -o parse-sase-auto,dry-run-sase-auto,dry-run-sase-auto-held` with the installed bob (budget 150 ms p95). A wrong guess plans twice: 44.5 ms p95 in a 45-line note on apollo, but 473 ms in a 1,014-line note, where the older bob already needed 270 ms.

[2027-01-02T10:52:40Z · bob-cli-1by.1.6] PROPOSED FOLLOW-UP: one bob-obsidian lib test is flaky under load — ToolRun 1bb7600de94c1b7498157b9af63aa577 failed in `-p bob-obsidian --lib` while docs-check ran beside it; the retained log dropped the name. All 11,947 lib tests passed alone, and the next full `sase tool run -v check` passed, with only docs changed between.

[2027-01-02T10:52:51Z · bob-cli-1by.1.6] bob capture keeps `sase @auto` for #agent tasks that wait or are Blocked, behind agents.capacity_pacing_waits (default false). Verified: sase tool run check passed (19,410 tests, fmt, clippy); just docs-check passed; tests/cli/capture/sase_auto_waits.rs covers all five Done-when points plus chains, inbox routing, ID-less previews and no gateway call. Latency on apollo, 80 runs: parse-sase-auto and dry-run-sase-auto within 5% p50 and 17% p95 of before; dry-run-sase-auto-held 44.5 ms p95 (45 lines), 473 ms at 1,014 lines after a wrong guess (270 ms before). Not measured on the Mac.

## Dependencies

- **Depends on:** [bob-cli-1by.1.3](bob-cli-1by.1.3.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [bob-cli-1by.1.7](bob-cli-1by.1.7.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1by.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.6/README.md) | [bob-cli-1by.1.6](bob-cli-1by.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4522f1d`](https://github.com/bobs-org/bob-cli/commit/4522f1d889ca92fc1227432d3f7c087f6cccca00) | feat(capture): keep \`sase @auto\` for agents that cannot start yet | [bob-cli-1by.1.6](bob-cli-1by.1.6.md) | 2027-01-02 05:54:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1by.1.6][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-1by.1.7][2] | Notes of earlier phases for turn-on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.7/README.md

<!-- sase:referenced-by:end -->
