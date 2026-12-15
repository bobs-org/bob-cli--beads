# Bead: bob-cli-b4 — Multivisor web UI on athena:8100 returns 500 (TemplateNotFound index.html); only the API works

[Bead Pages](../README.md) / bob-cli-b4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md) · **Size:** medium
**Created:** 2026-10-23 17:10:00 EDT · **Closed:** 2026-10-27 14:42:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-av][1] | av kept 8100 tailnet-reachable for this web UI |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-av/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `athena ~/.local/pipx/venvs/multivisor (multivisor.server web templates); user Supervisor program supervisor:multivisor`

On athena as bryan (2026-10-23 16:50 EDT):

\```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8100/          # 500
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8100/api/data  # 401 (API works)
\```

The `supervisor:multivisor` log shows `jinja2.exceptions.TemplateNotFound: index.html` for
every `GET /`. The pipx venv `~/.local/pipx/venvs/multivisor` (installed 2025-06-14;
`multivisor.py` patched 2026-10-21 by bob-cli-an.1) has no `templates/` or built frontend
under `site-packages/multivisor/server/`. The browser UI therefore cannot render at all.
Only the authenticated JSON API and the chezmoi `multivisor-cli --url athena:8100` alias
work. Epic bob-cli-an.6 (phase 6.3) kept port 8100 reachable from the tailnet for this UI,
per decision `multivisor_web_access = tailnet`.

Fix: install multivisor with its built web assets (the PyPI wheel or source plus the
`multivisor/server` Vue build), keeping the bob-cli-an.1 patch. Alternatively, decide with
Bryan to drop the web UI and keep API/CLI only. In that case, also narrow the 8100 audience
in tailnet `hosts/athena/supervisor/`. Verify `GET /` returns 200 after login and that
`verify_user_supervisor.py` still passes.


Bryan cannot use the Multivisor web UI from any device. That UI is the browser path for
controlling the root and user Supervisors, and the reason 8100 stays open on the tailnet.

## Notes

[2026-10-27T18:42:15Z · 14v] Verified 2026-10-27 on athena: curl http://127.0.0.1:8100/ returns 200 with the multivisor index.html, /assets/index-CVIBGdlM.js returns 200 (351 KB), /api/data still returns 401 (auth intact), and ~/.local/pipx/venvs/multivisor/.../multivisor/server/dist (index.html + assets/) was installed 2026-10-26 07:38. The multivisor process listens on 0.0.0.0:8100.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b4: Multivisor web UI on athena:8100 returns 500 (TemplateNotFound index.html); only the API works [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][1] | Batch-12 candidate ranking (security/content-loss tier) | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md

<!-- sase:referenced-by:end -->
