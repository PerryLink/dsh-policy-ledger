# dsh-policy-ledger

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Read-only install doctor and trust ledger for DeepSeek Harness — extracts declared capabilities and R0–R3 risk from local `.tgz` tarballs in memory, asserts snapshot consistency, and diagnoses install logs.**

![dsh-policy-ledger real tool card rendered in the DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

<!-- automd:compat -->
DSH `>=0.4.0-rc.1 <0.5.0-0` · Node `>=24.9.0 <25 || >=26.13.1` · Apache-2.0 · In-memory parser · Read-only default
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm total downloads: **5,844** (2026-10-31 to 2026-12-21, [official API](https://api.npmjs.org/downloads/point/2026-10-31:2026-12-21/dsh-policy-ledger); raw npm count incl. CI/mirrors/bots)
<!-- /automd:npm-downloads -->

## Overview

`dsh-policy-ledger` inspects third-party DeepSeek Harness (DSH) packages before installation without executing package code or extracting tarballs to disk. It parses local `.tgz` archives in memory to extract declared tools, bundle/client/bin/skill entries, build scripts, outbound hosts, and credential references, scoring each package from `R0` to `R3`.

When an installation fails, `install_diagnose` attributes raw install logs to `resolve`, `fetch`, `extract`, `link`, `build`, `activate`, or `unknown` with an error code, root cause, three actionable next steps, and confidence — and `install_bundle` exports a redacted evidence ZIP.

## Quick Start

Install the plugin into your DeepSeek Harness profile:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

### Try this first after install

> 帮我用自带样例做一次安装体检：这个包有什么能力、风险几级、装失败的那行日志是什么原因？

*(Bundled sample: `samples/quickstart/input`)*


Verify registration and run the bundled synthetic quickstart:

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

**First-run chat prompt:** *"Run an install doctor check on the bundled sample: list declared capabilities, score its R0–R3 risk level, and diagnose the failing install log."*

## Core Capabilities

- **In-memory capability snapshots (`trust_capability_snapshot`)**: Extracts `name`, `version`, `integrity`, `risk`, `caps`, `tool_names`, `outbound_hosts`, `cred_refs`, `build_scripts`, and `unknowns` without touching disk or executing code.
- **Deterministic R0–R3 scoring (`trust_risk_report` / `trust_risk_matrix`)**: Scores bundle/client/bin (`+1` each) and build scripts/outbound hosts/cred refs (`+2` each) into `R0`–`R3`, plus fleet-wide risk matrices.
- **Snapshot diff & tarball assertion (`trust_diff` / `trust_assert_tarball`)**: Tracks added/removed capabilities and risk escalations across snapshots, and re-reads tarballs to assert `pass` / `missing` / `extra` / `changed` without false passes.
- **Install-log attribution & environment probe (`install_diagnose` / `install_probe`)**: Classifies failures by stage with root causes and three actions; probes disk, write permissions, proxy env, `node`/`pnpm`, and an opt-in 5 s registry ping (`network: true`).
- **Redacted evidence ZIP (`install_bundle`, R1 local write)**: Replaces `token`, `secret`, `password`, and `api_key` values with `<redacted>` and bundles `incident.json`, `log.redacted.txt`, and `manifest.json` with SHA-256 hashes.

## How It Works

![dsh-policy-ledger capability ledger and install-log architecture](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Capability Ledger**: Parses `.tgz` archives in memory with `fflate` under strict size/entry caps (`8 MiB` input, `32 MiB` decompressed, `5000` entries) and persists deduplicated snapshots in the host `trust` storage domain.
2. **Incident Ledger**: Classifies install logs into failure stages and stores incident records.
3. **Reconciliation & Evidence Export**: Runs `trust_diff` / `trust_assert_tarball` against stored snapshots or emits redacted ZIP bundles for sharing.

![dsh-policy-ledger quickstart real CLI output](docs/assets/quickstart.png)

## Commands, Tools & UI

`dsh-policy-ledger` registers nine agent tools (including one deprecated alias) and provides the `dsh-policy-ledger` CLI:

| Tool | Risk | Purpose |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Parse local `.tgz` in memory and record declared capabilities + R0–R3 risk |
| `trust_diff` | R0 | Diff two saved snapshots for capability changes and risk escalations |
| `trust_assert_tarball` / `trust_assert` | R0 | Re-read `.tgz` and assert consistency against a snapshot (`trust_assert` is a deprecated alias) |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Break down risk factors or summarize fleet R0–R3 distribution |
| `install_diagnose` / `install_probe` | R0 | Diagnose install logs by stage and probe local environment (opt-in network ping) |
| `install_bundle` | R1 | Write redacted incident ZIP to `$DSH_TRUST_HOME/bundles/` |

Full environment variables, hard limits, and tool details are in [docs/configuration.md](docs/configuration.md).

## Configuration

No Schemastery config keys are required; `cordis.patch.yml` inserts a single row. Runtime paths are governed by three environment variables (see [docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: Root directory for `bundles/*.zip` and probe write checks (defaults to `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: Allowed root directories for `.tgz` and log inputs (defaults to host `cwd`; out-of-root paths fail with `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: Host storage root fallback.

## Security Boundaries, Permissions & Known Limitations

- **Zero execution of target packages**: Parses tarballs purely in memory without extracting to disk or running install scripts.
- **Archive bomb protection**: Enforces `8 MiB` `.tgz`, `32 MiB` decompressed, and `5000` entry limits (`E_TRUST_ARCHIVE_LIMIT` / `E_TRUST_TARBALL_LIMIT`).
- **Diagnostic signal, not security certification**: R0–R3 reflects declared surfaces only and does not act as an enforcement gate.
- **Alpha status**: Validated via synthetic fixtures and `pnpm gate:sku03` / `ACCEPTANCE.csv`.

## Compatibility

- **DeepSeek Harness**: `>=0.4.0-rc.1 <0.5.0-0`
- **Node.js**: `>=24.9.0 <25 || >=26.13.1`
- **Runtime dependencies**: `fflate`, `zod`

## Extensions & Advanced Usage

- **Restrict scannable roots**: Explicitly set `DSH_TRUST_INPUT_ROOTS` (`;` on Windows, `:` on POSIX) to confine tarball and log reads to approved directories.
- **Troubleshooting**: See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for install and permission recovery steps.

## FAQ

**Does `dsh-policy-ledger` automatically block or repair failed installs?**
No. It is a read-only diagnostic and trust ledger (only `install_bundle` writes local redacted ZIPs); it never mutates tarballs or enforces runtime policy gates.

**Does `install_probe` make network requests by default?**
No. Network connectivity is checked only when you explicitly pass `network: true` (5-second timeout).

**How does this relate to `dsh-install-audit` and `dsh-install-ledger`?**
Both `dsh-install-audit` and `dsh-install-ledger` were deprecated on `2026-12-06`; `dsh-policy-ledger` is the unified successor.

## Ecosystem & Interoperability

`dsh-policy-ledger` is the unified install-doctor and trust-ledger plugin in the PerryLink DeepSeek Harness plugin family. See [docs/family.md](docs/family.md) for the complete PerryLink plugin catalog.

## Development & License

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Licensed under the [Apache-2.0](LICENSE) License.

<!-- automd:footer -->
