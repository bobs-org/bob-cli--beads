# Bead: bob-cli-di — SASE editable reinstall drops core Justfile overrides and can downgrade the local wheel

[Bead Pages](../README.md) / bob-cli-di

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-df.2.1.4.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-df.2.1.4.land.md) · **Size:** medium
**Created:** 2026-10-28 04:27:15 EDT · **Closed:** 2026-10-28 15:30:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-vd][1] | Closed adjacent defect: an editable reinstall downgrading a local sase_core_rs wheel, also leaving bindings missing |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vd/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-df.2.1.4.2 note #3: local sase_core_rs 0.43.0 built from f4bf6074 was downgraded to published 0.42.7 by editable reinstall. At SASE ac23f63ee4, Justfile _install-venv forwards venv_dir/sase_core_dir to rust-install but runs bare nested just _core-overrides-arg for uv pip install -e. Landing reproduced the helper mismatch without building: with an opened valid core checkout passed via --set sase_core_dir and a scratch venv, the helper emits --overrides; the nested default invocation returns an empty string because the default core path is absent. Thus outer Justfile settings can be lost before resolving the exact pyproject pin. The phase called this a bare-name override issue; confirm whether any additional failure occurs when the override is actually emitted, rather than assuming that diagnosis. Preserve normal published-pin resolution when no local core/wheel is requested. Forward the effective settings or bind the actual local wheel through editable resolution, and regression-test both source and SASE_CORE_WHEEL paths. No fresh full install or downgrade was performed during landing; phase observation plus independent helper reproduction are the evidence. Same-type/all-type searches, last-week task sweep and active host epics found no duplicate or causal owner.

---

\## Bug

- **Location:** `Justfile::_install-venv, _setup, _core-overrides-arg in sase`

In a clean external SASE checkout at ac23f63ee4, open gh:sase-org/sase-core with sase repo. Compare just --set venv_dir <scratch> --set sase_core_dir <opened-core> _core-overrides-arg with the bare just _core-overrides-arg used inside editable reinstall: the former emits an override file, the latter emits nothing. Phase df.2.1.4.2 observed the resulting 0.43.0 to 0.42.7 downgrade during just install-venv.

Feature verification can silently run against a stale published Rust binding after successfully building the intended local source; the phase had to reinstall its cached wheel.

## Notes

[2026-10-28T14:51:13Z · bob-cli-df.land] B4 outer-land source corroboration for proposing bead df.2.1.4.2 #3: SASE 9a38ff35b1 Justfile still forwards explicit venv_dir/sase_core_dir to rust-install but calls bare nested just _core-overrides-arg at editable reinstall. No fresh install/downgrade experiment claimed. Remaining B4 repair should pass SASE_CORE_DIR as an inherited environment variable and verify the isolated wheel, leaving installer remediation here.

[2026-10-28T19:30:17Z · bob-cli-dp.land] Justfile override forwarding (SASE e6d44254b0) plus explicit SASE_CORE_DIR verification. install-venv ToolRun b3e48e8685b8ce822cdaa6090a70f3ca selected the opened core; governed SASE check 5d1634e22bc172fe358db97b9279961f toolchain reports sase-core-rs=0.43.0 (not the published 0.42.7 pin). Selected core commit ed8328f91e46, dirty_state clean. No selected-local downgrade. Published-pin fallback when no local core/wheel is requested remains intentional, not a remaining defect.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-di: SASE editable reinstall drops core Justfile overrides and can downgrade the local wheel [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dp.3][1] | Need the helper mismatch evidence and remaining work for editable reinstall overrides | 1 |
| read-by | [agent:bob-cli-dw.land][2] | Check whether the stale published sase-core-rs wheel in external sase checkouts duplicates di | 1 |
| read-by | [agent:bob-cli-vb.2--1][3] | Determine whether this task already tracks the core binding failure from bob-cli-vb.2 verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dp.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.2.md

<!-- sase:referenced-by:end -->
