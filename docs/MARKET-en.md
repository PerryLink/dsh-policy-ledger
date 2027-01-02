# Install Doctor & Trust Ledger (`dsh-policy-ledger`)

Run a read-only checkup before installing any third-party DeepSeek Harness plugin: parse local `.tgz` tarballs in memory to extract declared capabilities and R0–R3 risk, assert snapshot consistency, and diagnose install failure logs.

## What It Solves

- **In-Memory Inspection, Zero Execution**: Parses `.tgz` archives with `fflate` under strict anti-bomb limits (8 MiB input / 32 MiB decompressed / 5000 entries), never extracting to disk or running `postinstall` scripts.
- **Deterministic R0–R3 Risk & Diffing**: Includes `trust_capability_snapshot`, `trust_diff`, `trust_assert_tarball`, `trust_risk_report`, and `trust_risk_matrix` to track capability changes and risk escalations.
- **Log Diagnosis & Redacted Evidence Bundles**: `install_diagnose` pinpoints the failing stage (`resolve` / `fetch` / `extract` / `link` / `build` / `activate`) with three actionable fixes; `install_bundle` redacts secrets and exports a SHA-256-verified ZIP.

## Quick Start

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Try asking right after installation:

> Run an install checkup with the bundled sample: what capabilities does this package declare, what is its risk level, and why did that install log line fail?

## Safety Boundaries & Compatibility

- **Boundaries**: Read-only by default (only `install_bundle` writes redacted ZIPs under `$DSH_TRUST_HOME/bundles/`); restrict readable roots with `DSH_TRUST_INPUT_ROOTS`; `install_probe` stays offline unless `network: true` is explicitly passed.
- **Compatibility**: DSH `>=0.4.0-rc.1 <0.5.0-0` (`0.4.1-alpha.1` PTC default) · Node `^24.22.3 || >=26.13.1` · Apache-2.0.
