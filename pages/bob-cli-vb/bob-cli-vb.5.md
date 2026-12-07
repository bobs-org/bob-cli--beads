# Bead: bob-cli-vb.5 — Fire drill, live checks, and GitHub launch settings

[Bead Pages](../README.md) / [bob-cli-vb](README.md) / bob-cli-vb.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kp](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kp.md) · **Assignee:** `bob-cli-vb.5` · **Size:** small
**Created:** 2026-12-06 17:07:58 EST · **Closed:** 2026-12-06 21:20:14 EST
**Plan:** [202612/sase\_sh\_publish\_runway.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md)

## Description

launch-readiness: verify the deployed site state, run a build-only preview against the real vault note without editing it, apply GitHub topics and the polls setting, settle analytics with Bryan, and report the remaining human steps.

## Notes

[2026-12-07T02:15:12Z · bob-cli-vb.5] Launch-readiness findings: (1) live 301s confirmed for July URL + both legacy paths -> /blog/; /blog/ evergreen with no post links; feed_rss_created.xml valid XML, zero items; announce bar links /start/. (2) fire drill `just blog-preview ~/bob/sase_blog_contents.md --build-only` exit 0, strict build passed, 24 expected content blockers (missing title/slug, pseudo-footnotes, TODOs), zero structural failures — no converter gap; sase checkout git status clean. (3) GitHub topics set (ai-agents, coding-agents, agentic-coding, claude-code, codex, developer-tools, tui, python, rust); Discussions left disabled per polls=issues. (4) analytics question staged to Bryan. REMAINING HUMAN STEPS: vault blockers (title/slug, TODOs, pseudo-footnotes); upload docs/images/sase_social_card.png as GitHub social preview (no API); create type:poll issues for conclusion polls; analytics per Bryan answer; slug choice (research suggests why-i-built-sase); publish-day runbook.

[2026-12-07T02:19:54Z · bob-cli-vb.5--1] Analytics gate answered: Bryan selected Paste-the-site-token, but no token string was included in the answer (custom_feedback null). mkdocs.yml verified to have no analytics/beacon hook — repo stays empty until token is pasted. REMAINING: Bryan pastes Cloudflare site token, follow-up agent sets extra.analytics.token and verifies beacon renders.

[2026-12-07T02:20:03Z · bob-cli-vb.5--1] PROPOSED FOLLOW-UP: commit Cloudflare analytics token to mkdocs.yml and verify beacon renders once Bryan pastes the site token

[2026-12-07T02:20:14Z · bob-cli-vb.5--1] Launch-readiness verified: live 301s, evergreen /blog/, empty RSS feed, fire-drill build-only exit 0 with 24 expected content blockers and zero structural failures, GitHub topics set, Discussions off per polls=issues. Analytics gate answered — Bryan chose paste-token but pasted no token; mkdocs.yml confirmed with no analytics hook. Epic symbols clean. Remaining human steps: vault blockers, social preview upload, type:poll issues, token paste + beacon verify.

## Dependencies

- **Depends on:** [bob-cli-vb.4](bob-cli-vb.4.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vb.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.5.md) | [bob-cli-vb.5](bob-cli-vb.5.md) | 0 |
