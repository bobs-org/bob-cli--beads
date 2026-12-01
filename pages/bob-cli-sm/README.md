# Bead: bob-cli-sm — A start you did not size fits before the next event

[Bead Pages](../README.md) / bob-cli-sm

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ii](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ii.md) · **Assignee:** `bob-cli-sm.land`
**Created:** 2026-12-01 09:55:55 EST · **Closed:** 2026-12-01 14:05:00 EST
**Plan:** [202612/bare\_start\_fits\_before\_next\_event.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bare_start_fits_before_next_event.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bare_start_fits_before_next_event.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bare_start_fits_before_next_event.md

<!-- sase:links:end -->

## Description

A bare `=` (any Pomodoro start whose length was not typed) ends at the next open Event Task instead of running into it, and every client says so with a calm notice naming the cut and the `=5` escape, across bob-cli, Bob Mac Capture, and Obsidian `se<X>` + Tab.

## Notes

[2026-12-01T18:47:55Z · bob-cli-sm.land] LAND AUDIT / FOLLOW-UP TRIAGE: Read the epic and every note on sm.1 (1), sm.2 (6), and sm.3 (1), the approved plan, and commits c0f1db2a (CLI), e87ff0f1 (Mac), 096ddcf7 (plugins). All phases are closed; no child has a PROPOSED FOLLOW-UP entry. The accepted record_decision=yes branch is implemented in decisions:bare-start-fits-before-next-event; buffer targets, counted-length exemption, MEET/kept-ledger exemption, thin Mac presentation, and breaking CLI commit marker honor the governing decisions. CLI source uses a post-item rewrite rather than the planned before-rewrite fit; this leaves two confirmed epic defects: Work @sase:new-work= at 11:50 before Standup 1200-1230 writes/returns start 1150-1200 (10m), but pomodoro_link_destination.time_range remains (**1150-1215** [t:: 25m]); authored task text containing (**1150-1215** [t:: 25m]) is changed only in reported task_line to the fitted timer while the saved task retains its text. Reproduced with installed bob in isolated scratch vaults; exact source cause is apply_default_fit_to_item in current d96ba06a: destination rewrite compares only the plain clock representation while plan_capture_with_pomodoro_link builds the markup representation, and task_line replacement is unconditional. These are epic work, not new task beads. The original sm.1 plan explicitly deferred named-link fit/full suffix spelling but the phase omitted its proposed follow-up note. Reproduced ^sase:work-item#fix=5 emitting =fix2 and replacement ^sase:work-item#fix=fix2 refusing a duplicated name; pre-existing formatter originated in 273e09a7 (f6.4). Used sase_new_task, same/all-type searches, week sweeps, and active epic causal review: no duplicate or active causal owner; created small bug bob-cli-st and marked ready. Broad search hit bob-cli-v is unrelated Clippy cleanup, declined as a duplicate. No other proposals or unresolved phase notes remain.

[2026-12-01T18:48:00Z · bob-cli-sm.land] INTEGRATION REVIEW: CLI d96ba06a equals freshly fetched origin/master. Reviewed later commits 8df1f580 (moving-close ordering/final reporting), ca6cc4f1 (REOPEN LOG/Gmail anatomy), 39fb71cb (relate adapter), c72086cb/a1668b17 (clip placement), d96ba06a (xelatex), plus 125ba7fc and counted-snooze/cabinet work between epic creation and its first implementation. None adds a competing start timer or requires default-fit integration. Mac later 6f8df668 moving-close cues preserve the new per-item start-warning renderer; 759689b4 is PATH only. Plugin later 6ed82c08 updates task anatomy twins and 4518975a profiler source dirtiness; neither changes the default-fit fragments. The two meet_event_run vector files are byte-identical; current plugin node --test scripts/test-ledger-tools-meet-event-run.cjs passes 63/63 and npm run build:check passes. Independently confirmed Mac master CI 46705486551 succeeded for 6f8df668 and precommit 46709241156 succeeded; sm.2 environmental failures in notes 2-5 were resolved by note 6. No source integration edits needed beyond the two sm contract defects. sase bead epic-symbols bob-cli-sm is empty. No parent_bead is linked. The epic stays open pending the small repair tale, whose coder must run just check and finish this epic closeout in the same turn. Known unrelated current check failure bob-cli-ss was read (capture-language unused code after a1668b17); not independently reproduced in this audit and not corroborated.

[2026-12-01T19:05:00Z · bob-cli-sm.land] Closed the two default-fit report defects: decorated Pomodoro-link destinations now receive the fitted range, and authored task_line text is preserved unless the item is a pomodoro_start headline. Tests passed: event_start_warnings 33/33 and meet_event_run 14/14, including new-task dry-run/commit, counted =2 ledger parity, and existing plain-clock link representation. All three child phases are closed; governing decisions were reviewed; the epic symbol audit is empty. The post-start and post-audit integration review found no later CLI, Mac, or plugin drift at current linked heads (Mac 759689b4; plugins 4518975a); plugin vector/build checks and Mac gates remain green, including CI 46705486551 and precommit 46709241156. Canonical just check was run and failed at cargo fmt --check on unrelated active clip-epic files; this was recorded on bob-cli-sr and is not reported as passing. No just symvision recipe exists. Follow-up bob-cli-st remains ready; bob-cli-v was declined as an unrelated duplicate candidate. No child follow-up proposals remain.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sm.1](bob-cli-sm.1.md) | Default-fit rule, JSON contract, vectors, and docs in bob-cli | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sm.2](bob-cli-sm.2.md) | Calm fit banner and deduplicated warnings in Bob Mac Capture | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sm.3](bob-cli-sm.3.md) | Mirror the default fit in Obsidian se\<X\> + Tab | ✓ closed | medium | 2026-12-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sm: A start you did not size fits before the next event [closed]"]
    n1["bob-cli-sm.1: Default-fit rule, JSON contract, vectors, and docs in bob-cli [closed]"]
    n2["bob-cli-sm.2: Calm fit banner and deduplicated warnings in Bob Mac Capture [closed]"]
    n3["bob-cli-sm.3: Mirror the default fit in Obsidian se&lt;X&gt; + Tab [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sm.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.1/README.md) | [bob-cli-sm.1](bob-cli-sm.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sm.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sm.2.md) | [bob-cli-sm.2](bob-cli-sm.2.md) | 1 |
| [bbugyi200.athena.bob-cli-sm.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.3/README.md) | [bob-cli-sm.3](bob-cli-sm.3.md) | 1 |
| [bbugyi200.athena.bob-cli-sm.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sm.land.md) | [bob-cli-sm](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c0f1db2`](https://github.com/bobs-org/bob-cli/commit/c0f1db2aeff1bedad2b0754dd607fd7822201ed0) | feat(capture)!: fit default-length Pomodoros before events | [bob-cli-sm.1](bob-cli-sm.1.md) | 2026-12-01 10:47:39 EST |
| bob-plugins | [`bob-plugins@096ddcf`](https://github.com/bobs-org/bob-plugins/commit/096ddcf7cfff1818aa2bcbfa2f5f646b9955dad4) | feat(ledger-tools): empty-length se fits before the next event | [bob-cli-sm.3](bob-cli-sm.3.md) | 2026-12-01 11:10:19 EST |
| bob-mac-capture | [`bob-mac-capture@e87ff0f`](https://github.com/bobs-org/bob-mac-capture/commit/e87ff0f1711c85848c1cacc6f2b717de4add884c) | feat(capture): fit default-length starts before the next event in Mac panel | [bob-cli-sm.2](bob-cli-sm.2.md) | 2026-12-01 11:12:24 EST |
| bob-cli | [`b3967e9`](https://github.com/bobs-org/bob-cli/commit/b3967e9d3b62ad71302839c56c379c2530a3b1fb) | fix(capture): keep default-fit reports consistent | [bob-cli-sm](README.md) | 2026-12-01 14:06:48 EST |
| bob-cli--plans | [`bob-cli--plans@8c3fc81`](https://github.com/bobs-org/bob-cli--plans/commit/8c3fc8100ed2545407141dd54ea2c93108461909) | chore(plans): mark default-fit epic plan done | [bob-cli-sm](README.md) | 2026-12-01 14:07:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sm.3][1] | Need parent epic scope and sibling phase status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.3/README.md

<!-- sase:referenced-by:end -->
