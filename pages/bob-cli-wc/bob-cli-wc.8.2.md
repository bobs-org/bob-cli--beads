# Bead: bob-cli-wc.8.2 — Links cabinet and Walk footer conformance (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-wc.8](bob-cli-wc.8.md) / bob-cli-wc.8.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Assignee:** `bob-cli-wc.8.2` · **Size:** medium
**Created:** 2026-12-09 19:32:12 EST · **Closed:** 2026-12-09 23:33:23 EST
**Plan:** [202612/record\_links\_landing\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_landing_fixes.md)

## Description

links-cabinet-fixes: bring the record-card Links cabinet and Walk footer up to the bob-cli-wc spec: content-only paint keys, newest-mention snippets, group chip only across groups, eye-slash and a two-way Show hidden toggle, labelled lanes and focusable rows, album-title broken rows, mode-preserving jumps, the Walk empty-state fallback, and ladder tests.

## Notes

[2026-12-10T04:33:23Z · bob-cli-wc.8.2] Links cabinet + Walk footer conformance done in bob-plugins (uncommitted; land agent stitches). Split 241tg (998 lines) into 241tg (662) + new 241th body fragment (570). Content-only paintKey (revision out, hostGroup + per-position dates in); index read/result/clone/signature carry hostGroup. Cabinet: newest-dated snippet choice, Dec-8 dates only when present, group chip only across groups, two-way Show/Hide hidden with aria-pressed + eye-slash muted rows, labelled lanes/focusable rows/direction names, container query below 28rem, album-title broken rows, mode-preserving reveal jumps with mod/middle-click new tab. Footer empty state label-agnostic (records read Walk empty copy). Docs record-card/cabinets updated. Verified: npm run build, focused suites (cabinets-links 23, walk/rail/footer/ladder 127, cabinets/record/foot 168), full test:unit 11825 pass 0 fail, validate 12/12, test:perf 48 pass, docs:check pass, build --check clean. bob plugins sync refused per protected-deploy rule (tree uncommitted; vault keeps landed 92431b3 build) — land agent syncs after stitch. Live Obsidian pass unverified (needs deployed build).

## Dependencies

- **Depends on:** [bob-cli-wc.8.1](bob-cli-wc.8.1.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.2/README.md) | [bob-cli-wc.8.2](bob-cli-wc.8.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ecb1474`](https://github.com/bobs-org/bob-plugins/commit/ecb1474d72150d55a68e350cf300063357df2fd0) | feat(record-links): Links cabinet and Walk footer conformance | [bob-cli-wc.8.2](bob-cli-wc.8.2.md) | 2026-12-09 23:34:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.2][1] | check remaining notes and close state | 2 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread descendant notes for full nested closeout review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][2] | Re-read parent and sibling bead notes before deciding nested epic readiness | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
