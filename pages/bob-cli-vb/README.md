# Bead: bob-cli-vb — sase.sh publish runway for the SASE essay

[Bead Pages](../README.md) / bob-cli-vb

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kp](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kp.md) · **Assignee:** `bob-cli-vb.land`
**Created:** 2026-12-06 17:07:58 EST · **Closed:** 2026-12-06 22:05:38 EST
**Plan:** [202612/sase\_sh\_publish\_runway.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_sh_publish_runway.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md

<!-- sase:links:end -->

## Description

Once Bryan finishes ~/bob/sase_blog_contents.md, publishing it is mechanical: one fail-closed converter writes his exact words to sase.sh. The site has no July or May ghost posts, no hard-coded slug couplings, and no publish-day landmines. Every other channel is a pre-ordered human checklist with copy slots.

## Notes

[2026-12-07T02:37:34Z · bob-cli-vb.land] LANDER FOLLOW-UP TRIAGE: (1) stale sase_core_rs 0.44.2 wheel missing 61 bindings in opened sase checkouts (vb.1 #1, vb.2 #1, vb.4 #1): no duplicate (closed bob-cli-di is a different root cause). Reproduced on sase e6faa3a1b2; filed bug bob-cli-vd (medium, related link to bob-cli-di). vb.1's missing sase-macro-lsp parity symptom is folded into bob-cli-vd. (2) test_publication_without_target_warns_but_keeps_primary_successful (vb.3 #1): duplicate of bob-cli-jn (Rich wraps long checkout paths). Reproduced and +1'd. (3) TUI warmup GC flake (vb.3 #2): no duplicate; filed flake bob-cli-ve (large, root cause unknown). It passed on the lander's serial rerun. (4) Cloudflare analytics token (vb.5 #3): declined as a task bead. It is this epic's own plan step 4, which the plan accepts as answered or deferred. Bryan chose to paste the token but did not include it, so the only remaining step is human: Bryan pastes the public site token, then a one-line extra.analytics.token change in sase mkdocs.yml. It is recorded here and in the close note as a remaining human step.

[2026-12-07T03:05:38Z · bob-cli-vb.land] Verified all six phases against plan:202612/sase_sh_publish_runway.md and sase commits ff35c784ee, 6f34cbc354, 08c03e8d80, ce234382f4, cce669bd63, plus the vault launch note (10 Blocked tasks behind sase_blog#^v1-draft). Live 301s and GitHub topics confirmed; Discussions off per polls=issues; memory edit limited to sase docs_writing.md per memory_frozen_essays. Landing fixes: posts emit the resolved article:author URL; the Gemini-provider and sase-var-show guards exempt docs/blog/posts; blog_import verifies the rendered post (one H1, og:image:alt, non-empty article:author, byline, index link) in fixture-check, preview --build-only, and publish; section-number stripping matches bob's 1-3 digit grammar (1.1. stripped, 2024. kept). Integration: no post-epic sase or bob-cli change needs integrating. Follow-ups: bob-cli-vd filed for the stale core wheel in opened sase checkouts (vb.1/vb.2/vb.4 notes); bob-cli-jn +1 for the publication-outcome path wrap (vb.3 #1); bob-cli-ve filed for the TUI warmup GC flake (vb.3 #2); analytics token declined as a task because it is the plan's deferred human step: Bryan pastes the public Cloudflare site token, then extra.analytics.token is a one-line sase mkdocs.yml change. Verification this turn: targeted tests passed; just docs-check and the real-note blog-preview build passed with 24 expected content blockers and no structural failures; sase tool run check had 1,215 passed and only the known stale sase_core_rs wheel failure (bob-cli-vd). Remaining human steps: vault blockers (title/slug, TODOs, pseudo-footnotes), GitHub social-preview upload, type:poll issues, analytics token, slug choice, publish-day runbook.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vb.1](bob-cli-vb.1.md) | Retire old posts and remove July-slug couplings | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-vb.2](bob-cli-vb.2.md) | Blog configuration and frozen-essay guards | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-vb.3](bob-cli-vb.3.md) | Fail-closed vault-to-post converter and recipes | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-vb.4](bob-cli-vb.4.md) | Post card, portable mirror, and live verification | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-vb.5](bob-cli-vb.5.md) | Fire drill, live checks, and GitHub launch settings | ✓ closed | small | 2026-12-06 | 1 | 0 |
| [bob-cli-vb.6](bob-cli-vb.6.md) | Vault launch checklist project | ✓ closed | small | 2026-12-06 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vb: sase.sh publish runway for the SASE essay [closed]"]
    n1["bob-cli-vb.1: Retire old posts and remove July-slug couplings [closed]"]
    n2["bob-cli-vb.2: Blog configuration and frozen-essay guards [closed]"]
    n3["bob-cli-vb.3: Fail-closed vault-to-post converter and recipes [closed]"]
    n4["bob-cli-vb.4: Post card, portable mirror, and live verification [closed]"]
    n5["bob-cli-vb.5: Fire drill, live checks, and GitHub launch settings [closed]"]
    n6["bob-cli-vb.6: Vault launch checklist project [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vb.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.1/README.md) | [bob-cli-vb.1](bob-cli-vb.1.md) | 0 |
| [bbugyi200.athena.bob-cli-vb.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.2.md) | [bob-cli-vb.2](bob-cli-vb.2.md) | 0 |
| [bbugyi200.athena.bob-cli-vb.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.3/README.md) | [bob-cli-vb.3](bob-cli-vb.3.md) | 0 |
| [bbugyi200.athena.bob-cli-vb.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.4/README.md) | [bob-cli-vb.4](bob-cli-vb.4.md) | 0 |
| [bbugyi200.athena.bob-cli-vb.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.5.md) | [bob-cli-vb.5](bob-cli-vb.5.md) | 0 |
| [bbugyi200.athena.bob-cli-vb.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.6/README.md) | [bob-cli-vb.6](bob-cli-vb.6.md) | 0 |
| [bbugyi200.athena.bob-cli-vb.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.land.md) | [bob-cli-vb](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@27c8302`](https://github.com/bobs-org/bob-cli--plans/commit/27c8302d671b66e9826ff14f6dedaff66faac228) | chore(plan): mark sase blog epic done | [bob-cli-vb](README.md) | 2026-12-06 22:09:00 EST |
