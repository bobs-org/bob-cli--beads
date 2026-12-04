# Bead: bob-cli-uc.2.1 — Make Track Card mounts and header ownership reliable

[Bead Pages](../README.md) / [bob-cli-uc.2](bob-cli-uc.2.md) / bob-cli-uc.2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-uc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.md) · **Assignee:** `bob-cli-uc.2.1.land`
**Created:** 2026-12-04 06:24:11 EST · **Closed:** 2026-12-04 10:17:15 EST
**Plan:** [202612/track\_card\_ownership.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card_ownership.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/track_card_ownership.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card_ownership.md

<!-- sase:links:end -->

## Description

Complete bob-cli-uc.2 with one locally identified Track Card in both desktop views, verified source-backed frontmatter and header ownership, and passing real-Obsidian acceptance without changing stored track bytes.

## Notes

[2026-12-04T14:46:36Z · bob-cli-uc.2.1.land] LAND AUDIT BEFORE REMAINING TALE: Read this epic (no preexisting notes), all three closed child beads and every note, plan:202612/track_card_ownership.md and the parent own-the-page scope in plan:202612/track_card.md. Inspected bob-plugins commits b896064b, 6f0b6426, af7ac7c4, 512e65b9, 7f7abc5a and actual model/host/build/editor/Reading/lifecycle/recognizer/frontmatter/cabinet/harness source. Governing stored-projection, render-time absorption, rail, release and thin-client decisions are honored; no memory changed, so the parent reviewer decisions remain intact. The single recognizer validates both shapes, ownership follows accepted per-view mounts, local identity survives cold reports, Reading has its own source path, and cleanup fails open. Read the 157-check report attached to uc.2.1.3 #1: baseline 15, mounts 41, ownership 101, all pass, no skips. Its main.js SHA256 f8c6c8e0abba51fb5e0db956f69ac84cedfa0b023459d8162e81bff76171debb exactly matches committed 7f7abc5a (report was captured before that commit on dirty 512e65b9). Phase #3 records full npm test, docs and deployment passing. Fresh lander npm ci, build:check, and 120 focused Track/Card/frontmatter/cabinet/e2e tests passed with no skips.

INTEGRATION: Fetched bob-cli and bob-plugins; no upstream drift beyond e05de38ae and 7f7abc5a at review. The only non-child plugin commit since the start is 00a5cde2 property-editor row wrapping, already integrated and independent. Outer uc.1 CLI commit e05de38ae changes the stored header to split shape and adds latest/breakdown: both shapes already work, additive report fields are intentionally for later outer phases. No PR/base branch remains to integrate.

ALL PROPOSED FOLLOW-UP OUTCOMES: (1) uc.2.1.2 #2 ranker CPU clock flake corroborated existing ready task bob-cli-3w with +1, attributing the phase reproduction (31.92 ms vs 16 ms; passing unchanged/base retries); not caused by this epic. (2) uc.2.1.2 #3 and uc.2.1.3 #2 are the same writer-trailer presentation issue; routed to active outer bob-cli-uc as DISCOVERED ISSUE with a note on uc.4 for body polish, preserving stored bytes and empty-track behavior. No duplicate task. (3) uc.2.1.3 #3 singleton-navigation notice enhancement filed as small ready feature bob-cli-ue, with proposing bead link and the actual report notice. Navigation already works; this is independent feedback improvement. No proposals silently declined.

REMAINING EPIC WORK: docs/track-card.md says the Live Preview fallback widget can own the header, but 249zf3 explicitly releases both frontmatter/header claims; 249zf2 does likewise for Reading body fallback. The fail-open bullet names only Reading. The recognizer paragraph also overstates verification: grammar and canonical local identity are checked, but arbitrary grammar-preserving edits are not detected, and no report/schema authenticates field display text or the tally. A small tale corrects only this documentation, verifies it, and must itself close uc.2.1, mark 202612/track_card_ownership.md done, and close parent phase uc.2 normally. It must leave outer uc and its plan to the waiting land agent. Neither uc.2.1 nor uc.2 has any epic-symbol entries. No runtime integration edit is needed; closing now would leave the inaccurate ownership reference unresolved.

[2026-12-04T15:17:15Z · bob-cli-uc.2.1.land--1] Closeout tale verified: plugin npm run docs:check 449 passed and docs:inventory:check up to date; bob-cli just docs-check 450 passed; just check green (monitor vy0v6d, exit 0). docs/track-card.md correction (bob-plugins 701e1286, only change since audited 7f7abc5a, docs-only, no runtime drift): ownership requires the title-slot mount; Live Preview fallback widget and Reading body mount explicitly non-owning with fail-open covering both fallback paths; recognizer is generated-grammar plus local-identity only with no schema/report tally authentication; intact-header/edited-body distinction preserved. All three children closed (uc.2.1.1, uc.2.1.2, uc.2.1.3). Follow-ups: ranker CPU-clock flake corroborated to bob-cli-3w; writer trailer presentation routed to outer bob-cli-uc/uc.4 body polish; singleton-navigation notice filed as bob-cli-ue. No epic-symbol entries on uc.2.1; just symvision has no recipe in bob-cli or bob-plugins checkouts.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md) | [bob-cli-uc.2.1](bob-cli-uc.2.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@701e128`](https://github.com/bobs-org/bob-plugins/commit/701e128668a1598b3b760c2902f265dfa23e85dd) | docs(track-card): title-slot-only ownership with both fallback paths failing open | [bob-cli-uc.2.1](bob-cli-uc.2.1.md) | 2026-12-04 10:08:14 EST |
| bob-cli--plans | [`bob-cli--plans@a806eab`](https://github.com/bobs-org/bob-cli--plans/commit/a806eab2ae8697298150911486aa9b2d46fc86d2) | chore(plans): mark 202612/track\_card\_ownership done after closeout verification | [bob-cli-uc.2.1](bob-cli-uc.2.1.md) | 2026-12-04 10:18:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.2.1.1][1] | Need parent epic plan and decisions | 1 |
| read-by | [agent:bob-cli-uc.2.1.3][2] | Need the parent epic decisions and phase notes | 1 |
| read-by | [agent:bob-cli-uc.2.1.land--1][3] | Confirm closeout epic closed | 2 |
| read-by | [agent:bob-cli-uc.land][4] | Need the child epic scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md

<!-- sase:referenced-by:end -->
