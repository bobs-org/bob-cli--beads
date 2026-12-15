# Bead: bob-cli-t2.12 — Mac post-write gap note card

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.12` · **Size:** medium
**Created:** 2026-12-02 13:32:21 EST · **Closed:** 2026-12-03 02:30:46 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

mac_card: keep the capture panel open after a write that carries an offer and show the card with USED BEFORE recall and fill-instead.

## Notes

[2026-12-02T23:22:59Z · bob-cli-t2.12] PROPOSED FOLLOW-UP: Resolve the five reference-page budget errors that make just docs-check fail (configuration, json-outputs, bob-ledger-tools, bob-navigation-hotkeys, vault-format). This same set and counts reproduces on the clean bob-mac-capture base; the phase changes leave capture-panel and protocol within their budgets.

[2026-12-03T07:30:46Z · bob-cli-t2.12--9] Portable suite and exact-SHA macOS CI passed; the five docs budget errors reproduce on the clean base.

## Dependencies

- **Depends on:** [bob-cli-t2.11](bob-cli-t2.11.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t2.13](bob-cli-t2.13.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t2.3](bob-cli-t2.3.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t2.6](bob-cli-t2.6.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.12.md) | [bob-cli-t2.12](bob-cli-t2.12.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@6671b3a`](https://github.com/bobs-org/bob-mac-capture/commit/6671b3aae6670fed04f685223a09c05addba7709) | feat(capture): show post-write gap note card | [bob-cli-t2.12](bob-cli-t2.12.md) | 2026-12-02 18:26:28 EST |
| bob-mac-capture | [`bob-mac-capture@019c84f`](https://github.com/bobs-org/bob-mac-capture/commit/019c84f42af94f1ae12b20abedd612697e7a7087) | fix(capture): await picker state and skip stale rename previews | [bob-cli-t2.12](bob-cli-t2.12.md) | 2026-12-03 01:49:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.12--7][1] | Check assigned epic state and remaining work after exact-SHA CI investigation | 1 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.12.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->
