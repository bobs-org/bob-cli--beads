# Bead: bob-cli-z1.7 — Ctrl+\] translation and promotion strip

[Bead Pages](../README.md) / [bob-cli-z1](README.md) / bob-cli-z1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.7` · **Size:** small
**Created:** 2026-12-15 13:16:31 EST · **Closed:** 2026-12-15 20:47:23 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

## Description

req-birth-toggle-promote: translate note stamps to and from the req field in toggle_note_req and its JS twins without minting time, and strip the field from promoted project-seed titles.

## Notes

[2026-12-16T01:46:52Z · bob-cli-z1.7] PROPOSED FOLLOW-UP: flaky highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — failed once in a full parallel `just test` (name_busy after the first lock drops), passed 3/3 alone and in the next full run on the same tree; corroborates the follow-up already recorded on bob-cli-z1.1 and bob-cli-z1.5 (no task bead tracks it yet)

[2026-12-16T01:47:01Z · bob-cli-z1.7] PROPOSED FOLLOW-UP: epic plan follow-ups no phase recorded — (1) Mac agenda req badge decoding the additive req.created_at JSON (needs an exact-SHA macOS CI watch); (2) an echo-suppression toggle for req marks (echo_suppression = no shipped); (3) a nearest-ancestor note gate so child notes under a stamped req gate against that req, not the owner task; (4) revisit stamping reqs under [repeat::] owners once Tasks recurrence treatment of req children is verified

[2026-12-16T01:47:07Z · bob-cli-z1.7] PROPOSED FOLLOW-UP: bob-plugins reference pages sit at the 6000-word docs budget — docs/bob-navigation-hotkeys.md renders at ~5997 words and task-status-cycler.md just under the cap after this phase (both tripped `npm run docs:check` until trimmed); the next behavior doc added to either page will need a split or a trim pass

[2026-12-16T01:47:23Z · bob-cli-z1.7] Ctrl+] translation: Rust toggle_note_req (note_to_req, drawer lift, req_to_note) via new req_instants::{translatable_note_lead, req_line_from_note, note_line_from_req} — a plain unsigned non-00:00 *YYYY-MM-DD HH:MM* — lead becomes the trailing [created_at::] through req_birth_stamp against R (parent req effective birth, else owner created_at); M == R drops the lead plain; recurring owner / existing key / refused placement keep the lead verbatim; signed, 00:00, date-colon never translate; req->note writes the canonical lead from a valid field (no double lead, invalid fields verbatim); never mints a minute. Pinned by RW70–RW85 (writes.json) + req_instants unit tests incl. byte round trip. Carry stub keeps a valid field (carry_stub_keeps_field = yes) in Rust task_split/plan.rs and the nav JS split twin: SP75–SP77. JS: taskReqToggle twin (cycler 198 = nav 698) translates with options.reqContext (ledger api.reqInstants.context; cycler Ctrl+] passes it; without ledger the lead stays), JS req_has_nested copy now semantic text; promotion buildProjectSeedReqTaskLine strips req created_at via reqBirthRemove with or without ledger (nested reqs keep theirs), tested. Docs: task-requirements §3.3/§5/§6/§8/§10 (also repaired the §5 gesture table z1.6 split), task-instants witness row + Translation, carry, and promotion section, task-split SP index, fixture READMEs, plugin reference pages. Memory (memory_req_birth_minutes = yes, last phase to land): new decisions/requirements-carry-their-birth-minute; task-reqs-are-met-with-their-task and task-lines-carry-birth-and-close-minutes marked superseded-in-part with back-links; glossary task-requirement may-have list; sase memory init. Verified after fast-forwarding onto origin/master 3fe83329 (z1.5, additive conflicts resolved): cargo fmt --check, just lint exit 0, just test 16149 passed 0 failed, just docs-check pass; bob-plugins npm ci, build:check, npm test 12539+48 pass 0 fail, docs:check pass, bob plugins sync deployed cycler + nav. epic-symbols: none.

## Dependencies

- **Depends on:** [bob-cli-z1.6](bob-cli-z1.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md) | [bob-cli-z1.7](bob-cli-z1.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b425618`](https://github.com/bobs-org/bob-cli/commit/b425618d91ba98b8695ff92eec208e955f873108) | feat(reqs): translate note leads to req birth minutes on Ctrl+\] and keep them on carry stubs | [bob-cli-z1.7](bob-cli-z1.7.md) | 2026-12-15 21:09:27 EST |
| bob-plugins | [`bob-plugins@b115090`](https://github.com/bobs-org/bob-plugins/commit/b1150904f87414ad3f228d7a54c1fb848a5cb8dc) | feat(reqs): translate note leads to req birth minutes on Ctrl+\] and keep them on carry stubs | [bob-cli-z1.7](bob-cli-z1.7.md) | 2026-12-15 21:13:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.5][1] | Check sibling phase notes and status | 1 |
| read-by | [agent:bob-cli-z1.7][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md

<!-- sase:referenced-by:end -->
