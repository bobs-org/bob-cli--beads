# Bead: bob-cli-t6 — Vault root: org.md becomes root.md, with a Root Card

[Bead Pages](../README.md) / bob-cli-t6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.land`
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-03 08:00:03 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/vault_root_card.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:7c3d86caab91a71df92ab258 | attached via sase artifact create --bead |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md

<!-- sase:links:end -->

## Description

The Bob vault's parent tree ends at root.md: a modern, untyped, parentless, taskless hub identified by its path. Its new Root Card maps the vault (life, time, branches) calmly, reliably, and beautifully. org.md, every live link to it, and the converter path that could recreate it are gone. The Areas re-root has its own plan, waiting on Bryan's approval.

## Notes

[2026-12-03T07:59:25Z · bob-cli-t2.land] DISCOVERED ISSUE (bob-cli-t2.land): bob-plugins docs/bob-navigation-hotkeys.md (mounted as reference/plugins/bob-navigation-hotkeys.md) is 6077/6000 words and fails bob-cli just docs-check. Counted with bob_docs.markdown.count_words: 4fc2d01b (bob-cli-t6.3, open vault root command) took it 5999 -> 6050, and c30348e4 (bob-cli-t6.8.1.2) took it 6051 -> 6077. Gap Notes (bob-cli-t2) did not touch this page. The existing headroom task bob-cli-rs is corroborated.

[2026-12-03T11:47:44Z · bob-cli-s9.15.1.8.1.land] DISCOVERED ISSUE (bob-cli-s9.15.1.8.1.land--c landing audit, bob-plugins b3d5b357, bob-cli 9a592c46): (1) docs:check now fails with one hard lint error, docs/reference/plugins/bob-navigation-hotkeys.md at 6077/6000 words; the page was 5991 before this epic's 4fc2d01b (t6.3), a11850c0 (t6.2) and c30348e4 (t6.8.1.2) docs edits. Corroborated on existing headroom task bob-cli-rs. (2) scripts/test-navigation-hotkeys-vault-root.cjs, added by 4fc2d01b (t6.3), is not listed in package.json test:unit, so npm test never runs it; it passes 4/4 when run directly (node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-navigation-hotkeys-vault-root.cjs). Register it before this epic lands.

[2026-12-03T13:00:03Z · bob-cli-t6.land] LANDING (bob-cli-t6.land; bob-cli e8c5aa74 + comment edit, bob-plugins 27bd635c + landing edits).

VERIFIED: all 8 phases and nested epic bob-cli-t6.8.1 (3 phases) are closed; I read every epic, phase and nested note, the plan, and the actual code/commits. bob-cli 496add7b/f68df800/9ad2f2c8/ad296c2b/9a592c46/e8c5aa74: src/native/vault_root.rs exact-path identity, periods expect [[root]] (temporary [[org]] kept), props NoteKind::Root with type/parent diagnostics, @root -> root_holds_no_tasks with @mac_inbox rewrite in plan and live preview, docs Vault root contract intact after later doc condensation. bob-plugins 4fc2d01b/a11850c0/d8456388/606b394c/a95fd8a3/c30348e4/751dc496: Root Card species and 249za-zd fragments, Branches cabinet 241td, Areas absorption on root.md, open-vault-root command (unbound, per the plan's fallback, documented), at-root notice. Live vault: root.md migrated; Bryan already closed ^migrate-org-root. Memory edits stayed within the authorized glossary root-card/period-note/property-card/cabinet strands and decisions:vault-root-is-path-canonical (areas-hang-from-the-vault-root came from t6.8.1's own plan).

LANDING REPAIRS (epic-caused): (1) epic note #2: scripts/test-navigation-hotkeys-vault-root.cjs (t6.3) is now in test:unit; the bob-cli-t2.10 Gaps suite test-ledger-tools-gap-section.cjs (7/7) was also unregistered, so I added it in the same edit. (2) t6.6 #1: the root-card e2e print-native, failed-mount-native and hover-native rows no longer pass unconditionally. Print puts Reading in .print scope and requires the card to go, native Properties to return, and the card to come back. Failed mount stubs rootCardBuildMounted and requires native Properties with no ownership, then recovery. (3) Perf regression from d8456388 (t6.4): the tree-index build computed a Branches label for every note and sorted every parent bucket, taking it from ~14.5 to ~20 ms CPU (budget 30 ms; it tripped at 30.50 ms under load 15). Labels and sorting are now lazy and limited to the requested parent, memoized per index generation. The build measures ~15 ms again. ledger-tools 1.187.1, docs:gen, build:check ok. npm test: 11129 unit + 44 perf, 0 fail (after npm ci installed the already-declared CodeMirror deps). Real-app root-card e2e GO 41/41 checks, 32 shots, evidence file:explicit:7c3d86caab91a71df92ab258. bob plugins sync deployed. In bob-cli, the vault_root.rs/problems.rs comments now point at bob-cli-tm instead of the closed finish phase. just check: fmt ok; clippy blocked only by the unchanged 3 collapsible_if (pomodoro_close.rs:368/385, clip_placement.rs:489) tracked by bob-cli-tf. Test stage run separately (just test): 14333 passed, 0 failed. Plugin docs:check: lint (nav-hotkeys now under cap via 751dc496), drift, strict build and URLs pass. Its only failure is test_capture_token_coverage, already recorded on bob-cli-tk.

INTEGRATION: reviewed non-epic bob-cli commits since 496add7b (e0544cdb, b8cdc3c9, 3853ce41, cf4425fb, eb75da6f, 5498b5f0, d962ee6a, b246aedf, 312456f9, 1157a309, a9739ea0) and bob-plugins since 4fc2d01b (gaps 872f2fdd/861186f7/cfffc8b2/da3fc66b, viewport fixes, 0a73f79c/b3d5b357 docs, 5fac0684, 27bd635c). Root contract docs, the @root refusal and theme rules are preserved. No new code path bypasses vault-root identity, and every bank.md path check left without root.md is bank-specific behavior, not a species exclusion. Nothing else needed updating.

FOLLOW-UP TRIAGE: t6.1 #1 and t6.5 #3 (duplicate vault_cache module): declined, fixed by b8cdc3c9/3853ce41/a9739ea0. t6.1 #2 and t6.7 #6 (clippy): t1 sites fixed by 1157a309, rest tracked on bob-cli-tf; declined a duplicate. t6.1 #3, t6.2 #3, t6.3 #1, t6.4 #1, t6.7 #5 and epic note #1 (docs budgets): declined; d962ee6a/b246aedf/0a73f79c/b3d5b357/751dc496 resolved them and lint passes (validation.md develop warning only). t6.2 #1 (@codemirror/state MODULE_NOT_FOUND): declined; uninstalled declared deps, fixed by npm ci with no source change. t6.2 #2 (bank-375 tile overlap): reproduced on master and on pre-epic 8655c7f0, so not epic-caused; created bob-cli-to (bug, large, related bob-cli-r6). t6.6 #1: fixed in this landing. t6.7 #1 ([[org]] acceptance): no release contains 496add7b (latest v0.6.0); created bob-cli-tm (feature, small, related bob-cli-tj). t6.7 #2 (reach report and chip): created bob-cli-tn (feature, large). t6.7 #3 (^ch-jumper-keymaps): declined as a bead because it is Bryan's own GTD task, reported to him; note that Open vault root currently ships unbound. t6.7 #4 (^migrate-org-root): declined, Bryan already completed it 2026-12-03. The t6.8.1 subtree proposals were triaged by its own lander (notes #3/#4). Epic-symbols: none. No just symvision recipe exists.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-t6.1](bob-cli-t6.1.md) | bob-cli learns the vault root | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t6.2](bob-cli-t6.2.md) | Root Card species, title block, LIFE and TIME rows | ✓ closed | medium | 2026-12-02 | 1 | 2 |
| [bob-cli-t6.3](bob-cli-t6.3.md) | Open vault root, and Ctrl+- at the root | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t6.4](bob-cli-t6.4.md) | Branches cabinet and Areas absorption on the root | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t6.5](bob-cli-t6.5.md) | Migrate the live vault from org.md to root.md | ✓ closed | small | 2026-12-02 | 0 | 0 |
| [bob-cli-t6.6](bob-cli-t6.6.md) | Real-app acceptance and visual review | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t6.7](bob-cli-t6.7.md) | Docs sweep, memory, and skew cleanup | ✓ closed | medium | 2026-12-02 | 1 | 2 |
| [bob-cli-t6.8](bob-cli-t6.8.md) | Plan the Areas re-root for Bryan's approval | ✓ closed | xlarge | 2026-12-02 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t6: Vault root: org.md becomes root.md, with a Root Card [closed]"]
    n1["bob-cli-t6.1: bob-cli learns the vault root [closed]"]
    n2["bob-cli-t6.2: Root Card species, title block, LIFE and TIME rows [closed]"]
    n3["bob-cli-t6.3: Open vault root, and Ctrl+- at the root [closed]"]
    n4["bob-cli-t6.4: Branches cabinet and Areas absorption on the root [closed]"]
    n5["bob-cli-t6.5: Migrate the live vault from org.md to root.md [closed]"]
    n6["bob-cli-t6.6: Real-app acceptance and visual review [closed]"]
    n7["bob-cli-t6.7: Docs sweep, memory, and skew cleanup [closed]"]
    n8["bob-cli-t6.8: Plan the Areas re-root for Bryan's approval [closed]"]
    n9["bob-cli-t6.8.1: Areas re-root: the six top-level areas hang from root.md [closed]"]
    n10["bob-cli-t6.8.1.1: bob-cli roots the area graph at root.md [closed]"]
    n11["bob-cli-t6.8.1.2: Plugins and config follow the re-rooted tree [closed]"]
    n12["bob-cli-t6.8.1.3: Gate on hosts, re-parent the six areas, and record the decision [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n8 --> n9
    n9 --> n10
    n9 --> n11
    n9 --> n12
    n1 -.-> n5
    n1 -.-> n6
    n2 -.-> n4
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
    n10 -.-> n12
    n11 -.-> n12
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.1/README.md) | [bob-cli-t6.1](bob-cli-t6.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.2/README.md) | [bob-cli-t6.2](bob-cli-t6.2.md) | 2 |
| [bbugyi200.athena.bob-cli-t6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.3/README.md) | [bob-cli-t6.3](bob-cli-t6.3.md) | 1 |
| [bbugyi200.athena.bob-cli-t6.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.4.md) | [bob-cli-t6.4](bob-cli-t6.4.md) | 1 |
| [bbugyi200.athena.bob-cli-t6.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.6/README.md) | [bob-cli-t6.6](bob-cli-t6.6.md) | 1 |
| [bbugyi200.athena.bob-cli-t6.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.7/README.md) | [bob-cli-t6.7](bob-cli-t6.7.md) | 2 |
| [bbugyi200.athena.bob-cli-t6.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.1/README.md) | [bob-cli-t6.8.1.1](bob-cli-t6.8.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t6.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.2/README.md) | [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) | 2 |
| [bbugyi200.athena.bob-cli-t6.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.3/README.md) | [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-t6.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md) | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 3 |
| [bbugyi200.athena.bob-cli-t6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md) | [bob-cli-t6](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@4fc2d01`](https://github.com/bobs-org/bob-plugins/commit/4fc2d01b77138b323a93a9758e29b3d61e5547c5) | feat(navigation): add open vault root command | [bob-cli-t6.3](bob-cli-t6.3.md) | 2026-12-02 17:29:37 EST |
| bob-cli | [`496add7`](https://github.com/bobs-org/bob-cli/commit/496add7b94de300410737a1f366c34a6adfda36b) | feat(periods,capture)!: learn the vault root (root.md identity, @root refusal) | [bob-cli-t6.1](bob-cli-t6.1.md) | 2026-12-02 17:46:04 EST |
| bob-cli | [`f68df80`](https://github.com/bobs-org/bob-cli/commit/f68df80000eda47fd45e831d402adf2932fe31c1) | docs(memory): add Root Card glossary and vault-root path-canonical decision | [bob-cli-t6.2](bob-cli-t6.2.md) | 2026-12-02 17:57:41 EST |
| bob-plugins | [`bob-plugins@a11850c`](https://github.com/bobs-org/bob-plugins/commit/a11850c0de0a99eed59f985038dcede314cf7c71) | feat(ledger-tools): add path-canonical Root Card for root.md | [bob-cli-t6.2](bob-cli-t6.2.md) | 2026-12-02 17:58:09 EST |
| bob-plugins | [`bob-plugins@d845638`](https://github.com/bobs-org/bob-plugins/commit/d8456388bb0837a315d736d950e58c435abaedf3) | feat(cabinets): add root branches and areas absorption | [bob-cli-t6.4](bob-cli-t6.4.md) | 2026-12-02 18:54:04 EST |
| bob-plugins | [`bob-plugins@606b394`](https://github.com/bobs-org/bob-plugins/commit/606b394cceff841b0e3935d892b6028cbb8e352a) | feat(root-card): prove Root Card takeover in isolated Obsidian | [bob-cli-t6.6](bob-cli-t6.6.md) | 2026-12-02 19:43:17 EST |
| bob-cli | [`9ad2f2c`](https://github.com/bobs-org/bob-cli/commit/9ad2f2c88fed59467190c5b4faa251b6a2f9db28) | docs(finish): sweep vault-root docs and regenerate memory pages | [bob-cli-t6.7](bob-cli-t6.7.md) | 2026-12-02 20:02:26 EST |
| bob-plugins | [`bob-plugins@a95fd8a`](https://github.com/bobs-org/bob-plugins/commit/a95fd8a378e0f79ca79bf482f3f909b68837bdb9) | docs(root-card): cross-link vault contract, fix org.md to root.md | [bob-cli-t6.7](bob-cli-t6.7.md) | 2026-12-02 20:02:55 EST |
| bob-plugins | [`bob-plugins@c30348e`](https://github.com/bobs-org/bob-plugins/commit/c30348e43368113e867a7964e1b31c6ec29d6eb7) | feat(ledger-tools): hang top-level areas from the vault root | [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) | 2026-12-02 21:17:36 EST |
| chezmoi | [`chezmoi@8af73c6`](https://github.com/bbugyi200/dotfiles/commit/8af73c6641aa084f94835d1f5e5ae7332e1d9c3e) | feat(bob): open the Root Card Areas cabinet by default | [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) | 2026-12-02 21:18:13 EST |
| bob-cli | [`ad296c2`](https://github.com/bobs-org/bob-cli/commit/ad296c2bab952c18829a39f5b4d2c13075156466) | feat(areas)!: root the area graph at the vault root root.md | [bob-cli-t6.8.1.1](bob-cli-t6.8.1.1.md) | 2026-12-02 21:33:35 EST |
| bob-cli | [`e43c9a6`](https://github.com/bobs-org/bob-cli/commit/e43c9a6c4af926238d97424b49f63840c3dc6397) | chore(dev): let bob-host-currency find bob in ~/.cargo/bin over SSH | [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) | 2026-12-03 04:34:18 EST |
| bob-cli | [`e8c5aa7`](https://github.com/bobs-org/bob-cli/commit/e8c5aa74eaff0d893f3283f0b0f3e5dd3fa91a31) | test(areas): re-root CLI fixture expectations | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 2026-12-03 06:56:25 EST |
| bob-plugins | [`bob-plugins@751dc49`](https://github.com/bobs-org/bob-plugins/commit/751dc496255ebd63a8abaa77d032dde2e820d491) | docs(navigation): trim hotkey reference under word cap | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 2026-12-03 06:57:07 EST |
| bob-cli--plans | [`bob-cli--plans@fcdb14b`](https://github.com/bobs-org/bob-cli--plans/commit/fcdb14be765430ea23d4421e608796adfce7525a) | docs(plans): mark Areas re-root complete | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 2026-12-03 07:12:28 EST |
| bob-cli | [`1b566fd`](https://github.com/bobs-org/bob-cli/commit/1b566fd65944fc8fcb46f2116ebc337c38e04ccd) | chore(vault-root): point the temporary \[\[org\]\] allowance at its follow-up task | [bob-cli-t6](README.md) | 2026-12-03 08:01:47 EST |
| bob-plugins | [`bob-plugins@62a1958`](https://github.com/bobs-org/bob-plugins/commit/62a19581de442db3490467a0886c9d5d0104ba17) | fix(ledger-tools): label Branches children lazily and tighten Root Card e2e | [bob-cli-t6](README.md) | 2026-12-03 08:02:20 EST |
| bob-cli--plans | [`bob-cli--plans@e543a69`](https://github.com/bobs-org/bob-cli--plans/commit/e543a69542979db70692775d0edec85fb0576246) | docs(plans): mark the vault root card epic complete | [bob-cli-t6](README.md) | 2026-12-03 08:02:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Need the epic scope to route vault-root drift issues found while landing bob-cli-s9.15.1.8.1 | 1 |
| read-by | [agent:bob-cli-t6.1][2] | parent epic scope | 1 |
| read-by | [agent:bob-cli-t6.2][3] | Need parent epic DECISIONS, notes, and whether earlier phases already landed the card-core work | 1 |
| read-by | [agent:bob-cli-t6.6][4] | Need parent epic status and phase progress | 1 |
| read-by | [agent:bob-cli-t6.7][5] | need epic status and remaining phases | 1 |
| read-by | [agent:bob-cli-t6.8.1.land--1][6] | Confirm the containing root epic remains open for its own land agent | 2 |
| read-by | [agent:bob-cli-t6.land][7] | Confirm the close note stored correctly | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
