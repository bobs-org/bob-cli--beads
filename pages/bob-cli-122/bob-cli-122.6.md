# Bead: bob-cli-122.6 — Offer the machine menu while typing

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.6` · **Size:** medium
**Created:** 2026-12-21 16:10:19 EST · **Closed:** 2026-12-21 23:26:17 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

completion: add the MACHINE menu with one-key names, stop %sa at the colon, and chain %o:a into the menu, all inside the capture latency budgets.

## Notes

[2026-12-22T04:25:16Z · bob-cli-122.6] PROPOSED FOLLOW-UP: Report the machine in capture dry-run existing_sase_block — SaseBlockRecord in src/native/agents/requests.rs drops it (`machine: _`), though the phase-122.5 test and docs/reference/json-capture.md promise it. capture::tests::sase_blocks::inline_machine_marker_readdresses_and_machine_clear_is_safe fails on clean 42dfd9694 for this reason.

[2026-12-22T04:25:28Z · bob-cli-122.6] PROPOSED FOLLOW-UP: Update the 16 agents tests that fail on clean 42dfd9694 — native::agents claim_tests (6), requests_tests (7), anchor_tests (1), cli agents::requests_attachment_export_requires_one_index_digest_writer_and_json, and tests/agents_cache.rs (expects namespace_schema 2, gets 3). At least json_schema_snapshot and the cache test look like expectations not updated for the phase-122.2 machine-owner change; 5 export tests fail with not_writer because agents.writer is unset. bob-cli-11x.8.1.1 notes also saw the native::agents failures; no task bead tracks them.

[2026-12-22T04:25:37Z · bob-cli-122.6] PROPOSED FOLLOW-UP: Restore docs-check on master — lint fails on over-budget docs/reference/plugins/bob-ledger-tools.md (6029/6000) and bob-navigation-hotkeys.md (6026/6000); generated glossary.md and decisions.md are out of date; the published-URL gate fails on docs/develop/decisions.md:6995 -> /block-id-prompt/. None of these files changed in this phase; the other seven gates pass.

[2026-12-22T04:25:46Z · bob-cli-122.6] PROPOSED FOLLOW-UP: Consider not preselecting the default machine on an existing @route+id target — under default_row=explicit, Return on the untouched menu writes `athena`, which re-addresses a task that already names apollo. The preview shows the change and a second Return is needed, but completion cannot read the vault to warn. Decide in the Mac phase (bob-cli-122.10) or acceptance.

[2026-12-22T04:26:00Z · bob-cli-122.6] CONTRACT for bob-cli-122.10: the chain is auto_apply.lead {text, insert_at, insertion, cursor_after, continuation, footer_hint, requires?}, deliberately not the row-level lead, so the installed Mac app ignores it. Apply it as its own undo step after the tag row; when requires.existing_sase_block is "absent", apply only if the settled dry-run reports that state. Client-side rules left to the Mac: never chain on paste, IME, restored drafts or caret moves, and one Backspace/Escape removes the untouched lead. Menu context is sase_machine; new rewrite rule space_sase_recipe turns `%sase:#` into `%sase: #`. Host config already lists two machines, so once this bob is installed `%sa` stops at `%sase:` and an app without the MACHINE menu shows no rows there. Docs: docs/reference/json-capture.md#machine-menu.

[2026-12-22T04:26:17Z · bob-cli-122.6] MACHINE menu (sase_machine), one-key and prefix picks, %sa into the menu, %o:a lead, and space_sase_recipe are in; also fixed spaced prose (`%sase: apollo disk is full`) being read as a machine. Verified: just lint and fmt pass; full workspace suite run, 17 failures, all 17 also fail on clean 42dfd9694 (see follow-ups), none new; CLI reference regenerated and its test passes; script self-tests pass; docs-check still fails 3 gates on files this phase did not change. Not tested in the Mac app. Bench (local-install, two machines, vault clone, 120 alternating runs, p50 ms before->after): machine menu slot 8.5->9.8 (+15%, returned nothing before), typing in a recipe 8.5->8.1, %o:a 17.5->17.6, %sa rewrite 11.2->11.5, plain rewrite 10.0->9.9, typed parse 20.9->20.2; bench_capture dry-run plain 29.0->25.7, routed 32.3->29.0, typed 53.1->51.0 (11 runs). No lane over 20% in the 120-run set; the 11-run bench_capture pass showed the menu lane at 10.3->15.0 on a busy host.

## Dependencies

- **Blocks:** [bob-cli-122.10](bob-cli-122.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.5](bob-cli-122.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md) | [bob-cli-122.6](bob-cli-122.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f466f6f`](https://github.com/bobs-org/bob-cli/commit/f466f6f7c65ebf1308b1077c20825c379abed1ad) | feat(capture)!: offer the machine menu while typing | [bob-cli-122.6](bob-cli-122.6.md) | 2026-12-21 23:27:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.6][2] | Confirm the close and notes landed | 2 |
| read-by | [agent:bob-cli-122.7][3] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][4] | Check follow-ups already recorded by sibling phases | 1 |
| read-by | [agent:bob-cli-125.1.2--2][5] | This phase added the test that no longer compiles | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-125.1.2.md

<!-- sase:referenced-by:end -->
