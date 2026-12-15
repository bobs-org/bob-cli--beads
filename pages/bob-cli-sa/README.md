# Bead: bob-cli-sa — Cabinet keys: -0 for Properties and a two-way -- ladder that previews itself

[Bead Pages](../README.md) / bob-cli-sa

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6x.linker.w0` · **Assignee:** `bob-cli-sa.land`
**Created:** 2026-11-30 12:36:38 EST · **Closed:** 2026-11-30 20:32:02 EST
**Plan:** [202611/cabinet\_minus\_zero\_dash\_ladder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_minus_zero_dash_ladder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/cabinet_minus_zero_dash_ladder.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-ty][2] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_minus_zero_dash_ladder.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ty/README.md

<!-- sase:links:end -->

## Description

On every property card, a first `-` arms one cabinet pick that shows on the card and in the footer exactly what `--` will do; `-0` toggles Properties; bare `_` is Vim's again; and `--` closes an open Properties first, then fills the stack from the bottom and drains it from the top, one drawer per press, turning only at full or empty.

## Notes

[2026-12-01T01:32:02Z · bob-cli-sa.land] Land verification (bob-cli-sa.land). VERIFY: read the epic, all 5 phases, every note, and the plan. Reviewed bob-plugins commits 87f352b5 (ladder resolver, settle overlay, offref listener fix, temporal keyLive), d2f141ba (typed footer payload, target paint, CSS), 0e41ceee + 335e444c + f7a78928 (-0/-- grammar switch, _ back to Vim, minus guard deleted, Pick/Step commands, Command Mode rows, tooltips, e2e sequences), ddf02135 (docs + per-family live e2e), and bob-cli 9c1af813 (glossary strands). Source matches the plan's five ladder rules, the promise/intent refusal ('Cabinets changed — press - again'), --'s always-disarm rule, the no-op Notice, and the underscore_hint=yes one-time 'Properties moved to -0' hint. Memory stayed within the nine authorized strands. On master f488a4c8: build:check clean; focused suites cabinets-ladder/keys/chrome, walker-footer, schema-double-equals, property-card-fold/foot, command-mode-sheet, and offline cabinets e2e all PASS; npm run test:unit 10687 pass / 0 fail / 5 skipped; bob plugins sync 34 unchanged. bob-cli just check passed. EPIC-CAUSED FIXES BY LANDER: (1) glossary:bank-card still said 'Properties drawer, toggled with `_`'. Fixed to -0 under memory_glossary, ran sase memory init and just docs-gen; docs/reference/glossary.md regenerated. (2) scripts/preview-walker-footer.template.html: sa.3 gave the 420 px cabinet fixture a lead keycap but kept the '=== 5 keys' assertion, adding 6 failures. Replaced it with a realistic all-closed payload ('[-] open Areas') and separate lead and chip keycap assertions. The preview now fails only the 12 pre-existing n-create checks. INTEGRATION: post-start bob-plugins commits (obsidian-perf series, 9569c9e0 frozen MOVED lines, f488a4c8 day ribbon) and bob-cli commits do not touch cabinets or keys. Added grammar-change notes to bob-cli-qq, bob-cli-qr (home-cards fold wait is now '--'), and bob-cli-s5 (key dispatch replaced; acceptance since passed). just docs-check fails only on the pre-existing json-outputs.md budget. FOLLOW-UPS: sa.2#1 walker-footer n-create preview failures exist on pre-epic 87f352b5~1 (stale fixture lacks state: creatable) -> new task bob-cli-sh (ci, small). sa.3#1 glossary drift -> declined, resolved by sa.5 9c1af813 plus the bank-card fix. sa.3#2 editor-update CPU gate -> DISCOVERED ISSUE on active epic bob-cli-s9.13.1 (load-sensitive; fails pre-epic too, passes 2/3 at HEAD). sa.3#4 bob-emoji tracked vault files -> +1 bob-cli-cd. sa.4#1/sa.5#1 docs budget -> +1 bob-cli-s2 for json-outputs; the Mac Capture pages were declined, already trimmed upstream by bob-mac-capture 03fd884b (bob-cli-s8.6). The plan-mandated removal of the _ hint was never proposed by sa.3 -> filed bob-cli-si (feature, small, snoozed to 2026-12-15). Epic symbols: none.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sa.1](bob-cli-sa.1.md) | Ladder resolver, heading memory, and two listener/keycap fixes | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sa.2](bob-cli-sa.2.md) | Typed footer payload and on-card target painting | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sa.3](bob-cli-sa.3.md) | The atomic -0 / -- grammar switch | ✓ closed | medium | 2026-11-30 | 1 | 3 |
| [bob-cli-sa.4](bob-cli-sa.4.md) | Docs rewrite and per-family live acceptance | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sa.5](bob-cli-sa.5.md) | Glossary strands and generated bob-cli docs | ✓ closed | small | 2026-11-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sa: Cabinet keys: -0 for Properties and a two-way -- ladder that previews itself [closed]"]
    n1["bob-cli-sa.1: Ladder resolver, heading memory, and two listener/keycap fixes [closed]"]
    n2["bob-cli-sa.2: Typed footer payload and on-card target painting [closed]"]
    n3["bob-cli-sa.3: The atomic -0 / -- grammar switch [closed]"]
    n4["bob-cli-sa.4: Docs rewrite and per-family live acceptance [closed]"]
    n5["bob-cli-sa.5: Glossary strands and generated bob-cli docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sa.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sa.1/README.md) | [bob-cli-sa.1](bob-cli-sa.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-sa.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sa.2/README.md) | [bob-cli-sa.2](bob-cli-sa.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-sa.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sa.3.md) | [bob-cli-sa.3](bob-cli-sa.3.md) | 3 |
| [bbugyi200.apollo.bob-cli-sa.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sa.4/README.md) | [bob-cli-sa.4](bob-cli-sa.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-sa.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sa.5/README.md) | [bob-cli-sa.5](bob-cli-sa.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-sa.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sa.land/README.md) | [bob-cli-sa](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@87f352b`](https://github.com/bobs-org/bob-plugins/commit/87f352b5bb58036a31153607bb607e59c3443467) | feat(ledger-tools): add cabinet ladder resolver with settle overlay and tests | [bob-cli-sa.1](bob-cli-sa.1.md) | 2026-11-30 13:04:12 EST |
| bob-plugins | [`bob-plugins@d2f141b`](https://github.com/bobs-org/bob-plugins/commit/d2f141baf36e621c39b250438c3b3b4c68848a50) | feat(ledger-tools): add typed cabinet footer payload and dormant -- target paint | [bob-cli-sa.2](bob-cli-sa.2.md) | 2026-11-30 13:24:42 EST |
| bob-plugins | [`bob-plugins@0e41cee`](https://github.com/bobs-org/bob-plugins/commit/0e41ceee9bc1e5f0cb912b4492eef61746a09aa8) | feat(cabinets): switch property-card cabinet keys to -0 and -- | [bob-cli-sa.3](bob-cli-sa.3.md) | 2026-11-30 14:34:33 EST |
| bob-plugins | [`bob-plugins@335e444`](https://github.com/bobs-org/bob-plugins/commit/335e444c21d7b92dc16d195b768df6edaf36840f) | fix(cabinets): harden picker layout and settled ladder state | [bob-cli-sa.3](bob-cli-sa.3.md) | 2026-11-30 15:03:31 EST |
| bob-plugins | [`bob-plugins@f7a7892`](https://github.com/bobs-org/bob-plugins/commit/f7a7892879e3b1fd2c10305ca9cc59d298eb8816) | test(cabinets): ignore hidden footer keys in viewport probe | [bob-cli-sa.3](bob-cli-sa.3.md) | 2026-11-30 15:19:20 EST |
| bob-plugins | [`bob-plugins@ddf0213`](https://github.com/bobs-org/bob-plugins/commit/ddf02135768566d51ceb70a2d4afe074a388c17e) | docs(cabinets): rewrite keys to -0/-- and add per-family e2e | [bob-cli-sa.4](bob-cli-sa.4.md) | 2026-11-30 19:34:42 EST |
| bob-cli | [`9c1af81`](https://github.com/bobs-org/bob-cli/commit/9c1af813b5c1583c429d140a86a5475ae1eb1c4b) | docs(memory): update cabinet glossary and generated reference | [bob-cli-sa.5](bob-cli-sa.5.md) | 2026-11-30 19:53:11 EST |
| bob-cli | [`7ab5985`](https://github.com/bobs-org/bob-cli/commit/7ab598544c864852bfea9ded5607d3f75524abc7) | docs(memory): toggle bank-card Properties with -0 in glossary | [bob-cli-sa](README.md) | 2026-11-30 20:33:26 EST |
| bob-plugins | [`bob-plugins@686ed02`](https://github.com/bobs-org/bob-plugins/commit/686ed02acac87a011e1b9b29c2b5464513c2833a) | test(walker-footer): fix stale 420 px cabinet overlay preview fixture | [bob-cli-sa](README.md) | 2026-11-30 20:34:03 EST |
| bob-cli--plans | [`bob-cli--plans@0afca3e`](https://github.com/bobs-org/bob-cli--plans/commit/0afca3ee8f217688e8980b9711cd3fc924ce0344) | chore(plans): mark cabinet\_minus\_zero\_dash\_ladder done | [bob-cli-sa](README.md) | 2026-11-30 20:34:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][1] | Verify cabinet keymap change is closed and owns minus grammar | 1 |
| read-by | [agent:bob-cli-sa.1][2] | need epic scope and plan | 1 |
| read-by | [agent:bob-cli-sa.land][3] | Need the epic scope, children, and linked plan file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md

<!-- sase:referenced-by:end -->
