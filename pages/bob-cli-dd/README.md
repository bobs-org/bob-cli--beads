# Bead: bob-cli-dd — Backlog batch B3: Mac and plugin flakes, plus lossless theme rename

[Bead Pages](../README.md) / bob-cli-dd

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-da.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-da.land.md) · **Assignee:** `bob-cli-dd.land`
**Created:** 2026-10-27 18:53:10 EDT · **Closed:** 2026-10-27 21:16:32 EDT
**Plan:** [202610/backlog\_batch\_b3.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b3.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/backlog_batch_b3.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:fa4ace51d80102d46ddc2d50 | attached via sase artifact create --bead |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b3.md

<!-- sase:links:end -->

## Description

Resolve bob-cli-d4, bob-cli-d9, and bob-cli-dc with reproducible verification, then continue the bounded backlog chain.

## Notes

[2026-10-28T00:30:50Z · bob-cli-dd.land] FOLLOW-UP TRIAGE: Reviewed all phase notes; the only PROPOSED FOLLOW-UP is dd.3 note #1. Independently reproduced catalog::protocol_1_parses_with_schema_version_one at 04211926 (cargo test --test cli catalog::protocol_1_parses_with_schema_version_one -- --exact --nocapture): expected 54, actual 55. Traced to closed db commit 0a896a45 adding themes-split and updating only the lib count. No semantic duplicate after same-type/all-type search and last-week sweeps; inspected all 11 active epic scopes, no causal active owner. Created small ready CI task bob-cli-de, linked to proposing dd.3 and originating db. No proposal declined or left untriaged. This is unrelated to dd rename changes and stays outside remaining-work repair scope.

[2026-10-28T00:37:08Z · bob-cli-dd.land] LAND AUDIT before remaining-work tale: audited epic, linked plan, all notes on dd.1/.2/.3, original d4/d9/dc, prior ci, and concurrent db; no epic DECISIONS and no parent_bead. Read actual commits/source at bob-cli 04211926, Mac 88757e9, plugins 8baf763. Only non-epic primary commit since creation is db 0a896a45; rename retains its journal tuple (ts,host,path,line) and split helper semantics; no non-epic linked-repo drift. Fresh plugins checks: runner file 13/13, npm test 3847/3847, validate 8/8; d9 closed. Landed Mac run 40607856306/job 122551741212/attempt 1/exact SHA 88757e97c4d761e4fbbf4829c1ed6badb7db36af passed both current-tab nodes, full Test, and all required later gates; focused earlier run has both nodes passing 20x each; d4 closed. REMAINING ACCEPTANCE GAP: isolated offline CRLF Git fixture with JOB followed by a space or space-tab returns verify_failed and rolls back a correct byte-preserving rename; no-suffix control succeeds. without_name_tail uses a parsed trim_end body as physical strip_suffix, so on trailing whitespace it returns the entire line and verification rejects the intended change. Existing new writer unit test misses the transactional verifier, and CLI CRLF test has no suffix whitespace. This is explicit dd.3 acceptance still unfinished, not a new unrelated task. Durable full audit and runnable reproduction: file:explicit:fa4ace51d80102d46ddc2d50 (Mac state there predates the subsequently completed landed run reported here). Temporary diagnostic source probe was restored byte-for-byte. Planning a medium tale limited to exact-byte verifier/regression repair and this epic closeout in the coder turn, without waiting for its own commit. No just check/full run in this planning turn; focused catalog test reproduces unrelated de. Follow-up triage is complete in prior note: sole dd.3 proposal -> small ready CI task bob-cli-de, none declined. epic-symbols empty; no just symvision recipe. Leave dd/dc and B3 plan open until the repair and acceptance complete.

[2026-10-28T01:16:32Z · bob-cli-dd.land--3] B3 landing complete. All three phases closed; original d4 and d9 already closed; dc closed with this landing. epic-symbols bob-cli-dd: no --epic-symbol entries. parent_bead: none. just symvision: no such recipe.

Mac d4: bob-mac-capture 88757e97c4d761e4fbbf4829c1ed6badb7db36af, clean tree, no non-epic drift. Landed CI run 40607856306 / job 122551741212 / attempt 1 passed both current-tab nodes, full Test, and later required gates; focused run 40603214971 had 20x each node.

Plugins d9: bob-plugins 8baf76398048612cc0ed1c7b7b03537c87056b3b, clean tree, no non-epic drift. Landing checks: test-command-mode-runner.cjs 13/13, npm test 3847/3847, npm run validate 8/8.

Rename dc: remaining-work verifier re-derives expected after-images so suffix whitespace no longer fails a correct rename. Focused themes_rename (monitor 1j352jfv3m0r) exit 0; focused themes_split (monitor 0hqwq069dzd6, tool 88b15e0e70345a9ad613a5c2a570f497) 7/7. just check (monitor m97qqcmn090r, tool ba90bfaa3a6cdb825202411ebcff45c1) failed only catalog::protocol_1_parses_with_schema_version_one at tests/cli/catalog.rs:42 left=55 right=54 (CLI 2318 passed / 1 failed). That baseline belongs to ready bob-cli-de from closed db commit 0a896a45; it is outside B3 and was not folded in. Follow-up triage: sole dd.3 proposal became de; none declined.

Primary HEAD 0421192684d525f556f44aa35a6e5ff61ef3660b plus remaining-work rename.rs / themes_rename.rs verifier repair.

[2026-10-29T02:08:55Z · sase-1ph.land] bob-cli TRUE ON MASTER AGAIN (sase-1ph.land, 2026-10-28). The rename-verifier repair that bob-cli-dd.land--3 reported (trailing spaces/tabs after a Pomodoro name no longer fail verify_renamed) was lost at an epic-plan handoff (bob-cli-e0) and never reached bob-cli master. Epic sase-1ph ported it onto current master as bob-cli 687375eb (sase-1ph.5). verify_renamed re-derives the after-image with plan_file and feeds it to the shared verify_raw_tail_splice instead of without_name_tail. bob themes split had the same defect and is fixed the same way, with regressions themes_rename_ and themes_split_preserves_trailing_whitespace_and_mixed_endings_offline plus verifier_fixture unit tests. Collateral, terminator, and mapping rewrites are still rejected. bob-cli check e715c6c9087292afa2adf720ef1953ac passed. The plans-sidecar tale 202610/backlog_b3_rename_closeout.md is now status: done. -P

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-dd.1](bob-cli-dd.1.md) | Stabilize the Highlights current-tab test | ✓ closed | large | 2026-10-27 | 1 | 1 |
| [bob-cli-dd.2](bob-cli-dd.2.md) | Prove FIFO writers and overlapping readers without a wall-clock race | ✓ closed | medium | 2026-10-27 | 1 | 1 |
| [bob-cli-dd.3](bob-cli-dd.3.md) | Preserve every byte outside renamed theme spans | ✓ closed | small | 2026-10-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dd: Backlog batch B3: Mac and plugin flakes, plus lossless theme rename [closed]"]
    n1["bob-cli-dd.1: Stabilize the Highlights current-tab test [closed]"]
    n2["bob-cli-dd.2: Prove FIFO writers and overlapping readers without a wall-clock race [closed]"]
    n3["bob-cli-dd.3: Preserve every byte outside renamed theme spans [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-dd.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dd.1.md) | [bob-cli-dd.1](bob-cli-dd.1.md) | 1 |
| [bbugyi200.athena.bob-cli-dd.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.2/README.md) | [bob-cli-dd.2](bob-cli-dd.2.md) | 1 |
| [bbugyi200.athena.bob-cli-dd.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.3/README.md) | [bob-cli-dd.3](bob-cli-dd.3.md) | 1 |
| [bbugyi200.athena.bob-cli-dd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dd.land.md) | [bob-cli-dd](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@8baf763`](https://github.com/bobs-org/bob-plugins/commit/8baf76398048612cc0ed1c7b7b03537c87056b3b) | test(command-mode): prove writer FIFO and overlapping reads without wall-clock | [bob-cli-dd.2](bob-cli-dd.2.md) | 2026-10-27 19:07:15 EDT |
| bob-cli | [`0421192`](https://github.com/bobs-org/bob-cli/commit/0421192684d525f556f44aa35a6e5ff61ef3660b) | fix(themes): preserve every byte outside renamed theme spans | [bob-cli-dd.3](bob-cli-dd.3.md) | 2026-10-27 19:12:02 EDT |
| bob-mac-capture | [`bob-mac-capture@88757e9`](https://github.com/bobs-org/bob-mac-capture/commit/88757e97c4d761e4fbbf4829c1ed6badb7db36af) | test(refs): stabilize Highlights current-tab sync with bounded git backfill wait | [bob-cli-dd.1](bob-cli-dd.1.md) | 2026-10-27 20:17:50 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-db.land][1] | Check whether the rename byte-preservation epic is closed and how it integrated with db split helpers | 1 |
| read-by | [agent:bob-cli-dd.2][2] | Need epic DECISIONS before implementing phase | 1 |
| read-by | [agent:bob-cli-dd.3][3] | Need epic DECISIONS | 1 |
| read-by | [agent:bob-cli-dw.land][4] | Check whether its lander reported setting plan status done before its successor plan handoff | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-db.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
