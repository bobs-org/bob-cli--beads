# Bead: bob-cli-te.2 — install-all consults bob-mac-capture's exact-SHA CI before building

[Bead Pages](../README.md) / [bob-cli-te](README.md) / bob-cli-te.2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ja](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ja.md) · **Assignee:** `bob-cli-te.2` · **Size:** medium
**Created:** 2026-12-02 18:09:04 EST · **Closed:** 2026-12-02 18:13:28 EST
**Plan:** [202612/mac\_capture\_red\_master\_install.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_capture_red_master_install.md)

## Description

install_ci_gate: scripts/install_all looks up the pulled bob-mac-capture SHA's macOS CI Build verdict with bounded gh calls, acts on a red verdict, hints on local-only failures, and adds tests and docs.
