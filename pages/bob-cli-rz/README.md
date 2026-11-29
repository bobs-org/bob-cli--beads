# Bead: bob-cli-rz — Cabinet count thresholds and a child-Prose cabinet

[Bead Pages](../README.md) / bob-cli-rz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hs](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hs.md) · **Assignee:** `bob-cli-rz.land`
**Created:** 2026-11-29 06:21:04 EST
**Plan:** [202611/cabinet\_count\_thresholds.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/cabinet_count_thresholds.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md

<!-- sase:links:end -->

## Description

Each property-card cabinet can start open based on how many items it holds, using `{ open_up_to: N }` rules in Bob's config.yml. The rule is decided once per session, so a cabinet never snaps shut while it is being read. Bryan's chezmoi config ships considered defaults. Area, project, and prose cards gain a derived Prose cabinet that lists their direct child prose notes.

## Notes

[2026-11-29T16:40:49Z · bob-cli-rz.land] FOLLOW-UP TRIAGE (all proposals are from bob-cli-rz.4): #1, cabinet-count latch decision record, declined with no task: the human reviewer via Telegram explicitly left memory_decision_record=false; sase_memory_write says human-declined memory changes file nothing. #2, stored Projects Closed fold, retained as epic work: the approved rollout acceptance explicitly requires bob.md Projects open with Closed collapsed. Commit 4d6d8ee2 weakened the e2e instead of meeting it; the landing tale must implement the stored-group fold and restore that assertion. Related bob-cli-qv concerns a separate obsolete standalone-anchor e2e expectation, not this accepted behavior; do not duplicate it. #3, Find/Outline/Records live failures, corroborated with a DISCOVERED ISSUE note on active causal epic bob-cli-qq after task searches, the last-week task sweep, active-epic sweep, and reads of qq/qq.3/qq.7/rp/qv. No new task: qq already owns these exact pre-existing failures in its landing-blocker note #5. All proposal outcomes are recorded here before proposing the landing tale.

[2026-11-29T16:43:17Z · bob-cli-rz.land] LAND AUDIT: Read the epic scope/DECISIONS, all four child beads and every note, plan:202611/cabinet_count_thresholds.md and the accepted research after refreshing its sidecar. Verified source and epic commits a89017b2/68bed1f5/9350c152 plus rollout through bob-plugins 4d6d8ee2, bob-cli 921a6f26/830c83f2/ce120843, and chezmoi c43a3d3c. Counts, precedence, latches, Outline routing, cold/warm Prose recovery, config thresholds (Records=5), and exactly four approved glossary edits are present; no decision record was added. Verified rz.1 promised the rq fix via rq note #1. Existing nine focused cabinet suites pass. Fetched upstream: no drift ahead of these checkouts. Reviewed non-epic changes since start: bob-cli 976fa79f, plugins 1bfff624/74bb5f64/2341515a, chezmoi c88332ef; task editing/inbox routing and skill manifest updates require no cabinet integration. epic-symbols is empty. parent_id is null. NOT READY TO CLOSE: (1) approved bob.md Closed fold acceptance was weakened in 4d6d8ee2; stored closed rows still all show. (2) Reproduced with the shipped Prose harness: two mounted views of Areas/work.md plus a new child produce only pane-a repaint; cabinetProseHandleBuilt updates a shared path digest before pane-b is considered. (3) Changing kid.md title/summary updates the tree label but leaves homeCardFootExtra cabinetDigest unchanged, because cabinetProseDigestOf hashes only paths. The landing tale covers these three bounded gaps, required verification/deploy, and this epic close plus plan done in its own final step, with no dependency on its future commit SHA or CI. No source integration edits made during this audit.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-rz.1](bob-cli-rz.1.md) | Trustworthy cabinet counts and the applied.count contract | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [bob-cli-rz.2](bob-cli-rz.2.md) | open\_up\_to grammar and the per-session default latch | ✓ closed | medium | 2026-11-29 | 1 | 2 |
| [bob-cli-rz.3](bob-cli-rz.3.md) | Outline router fix and the derived Prose cabinet | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [bob-cli-rz.4](bob-cli-rz.4.md) | Chezmoi defaults, real-Obsidian acceptance, and memory | ✓ closed | medium | 2026-11-29 | 1 | 10 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rz: Cabinet count thresholds and a child-Prose cabinet [in_progress]"]
    n1["bob-cli-rz.1: Trustworthy cabinet counts and the applied.count contract [closed]"]
    n2["bob-cli-rz.2: open_up_to grammar and the per-session default latch [closed]"]
    n3["bob-cli-rz.3: Outline router fix and the derived Prose cabinet [closed]"]
    n4["bob-cli-rz.4: Chezmoi defaults, real-Obsidian acceptance, and memory [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.1/README.md) | [bob-cli-rz.1](bob-cli-rz.1.md) | 1 |
| [bbugyi200.athena.bob-cli-rz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.2.md) | [bob-cli-rz.2](bob-cli-rz.2.md) | 2 |
| [bbugyi200.athena.bob-cli-rz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.3/README.md) | [bob-cli-rz.3](bob-cli-rz.3.md) | 1 |
| [bbugyi200.athena.bob-cli-rz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.4/README.md) | [bob-cli-rz.4](bob-cli-rz.4.md) | 10 |
| [bbugyi200.athena.bob-cli-rz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md) | [bob-cli-rz](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@a89017b`](https://github.com/bobs-org/bob-plugins/commit/a89017b2fca693d123eaf7f4c3c5b33b79d40d5a) | feat(ledger-tools): trustworthy cabinet counts and applied.count | [bob-cli-rz.1](bob-cli-rz.1.md) | 2026-11-29 06:39:55 EST |
| bob-cli | [`921a6f2`](https://github.com/bobs-org/bob-cli/commit/921a6f2626e34ea7257e01e7a4655d58785d9823) | docs(config): document cabinet threshold defaults | [bob-cli-rz.2](bob-cli-rz.2.md) | 2026-11-29 07:06:27 EST |
| bob-plugins | [`bob-plugins@68bed1f`](https://github.com/bobs-org/bob-plugins/commit/68bed1f53cf4a43864395658fbba39d85c0b25bc) | feat(cabinets): support count thresholds and session latches | [bob-cli-rz.2](bob-cli-rz.2.md) | 2026-11-29 07:06:50 EST |
| bob-plugins | [`bob-plugins@9350c15`](https://github.com/bobs-org/bob-plugins/commit/9350c1522cea03f444698803c2c0f7ce2b107f43) | feat(cabinets): outline router fix and derived prose cabinet | [bob-cli-rz.3](bob-cli-rz.3.md) | 2026-11-29 07:25:55 EST |
| bob-cli | [`830c83f`](https://github.com/bobs-org/bob-cli/commit/830c83f2ee149234f89b6e0d59283252de775bc8) | docs(cabinets): document count-based cabinet defaults | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:01 EST |
| bob-plugins | [`bob-plugins@ae195eb`](https://github.com/bobs-org/bob-plugins/commit/ae195eb574101820c9b7e09fe5b09b84edc917fd) | test(cabinets): cover count-based Obsidian rollout | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:24 EST |
| chezmoi | [`chezmoi@c43a3d3`](https://github.com/bbugyi200/dotfiles/commit/c43a3d3cae100e8e2d25b212151806d0f12b6e7f) | feat(config): set count-based cabinet defaults | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:49 EST |
| bob-plugins | [`bob-plugins@2c6c83a`](https://github.com/bobs-org/bob-plugins/commit/2c6c83aa6fb692c061680898488a61ba17ad2615) | fix(cabinets): repaint prose cabinet after plugin reload | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:54:50 EST |
| bob-cli | [`ce12084`](https://github.com/bobs-org/bob-cli/commit/ce120843e45ceb0c4e6f9a9951540194f43011c5) | docs(glossary): clarify Prose cabinet keyboard behavior | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:14:13 EST |
| bob-plugins | [`bob-plugins@32ad914`](https://github.com/bobs-org/bob-plugins/commit/32ad9141b09a9c84d3bbd1cd8a5edc60a6b776d5) | docs(plugins): refresh generated plugin inventory | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:14:34 EST |
| bob-plugins | [`bob-plugins@f47816b`](https://github.com/bobs-org/bob-plugins/commit/f47816b1f0c24573612c7cc7ddf259613e069a26) | fix(cabinets): restore derived cards and heading navigation | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:45:29 EST |
| bob-plugins | [`bob-plugins@65c9b9a`](https://github.com/bobs-org/bob-plugins/commit/65c9b9a56cb698ea1c1f7f14b9f1ece48b892156) | test(cabinets): harden real Obsidian acceptance probes | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 10:15:42 EST |
| bob-plugins | [`bob-plugins@3ff1bbe`](https://github.com/bobs-org/bob-plugins/commit/3ff1bbe8ab0053e9f21c018de32c8c3abee90fe4) | fix(cabinets): recover prose mounts and harden acceptance probes | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 10:49:52 EST |
| bob-plugins | [`bob-plugins@4d6d8ee`](https://github.com/bobs-org/bob-plugins/commit/4d6d8ee288f42a664c21075274ce24830aa28e40) | fix(cabinets): rebuild cards when the derived Prose cabinet warms | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 11:34:13 EST |
| bob-plugins | [`bob-plugins@b6f6dc9`](https://github.com/bobs-org/bob-plugins/commit/b6f6dc96ecd1cea452d4f8845520253540ec4ede) | fix(cabinets): fold stored Closed group and refresh Prose cabinets per view and metadata | [bob-cli-rz](README.md) | 2026-11-29 12:26:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rz.1][1] | Need parent epic scope, notes, and whether earlier work landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.1/README.md

<!-- sase:referenced-by:end -->
