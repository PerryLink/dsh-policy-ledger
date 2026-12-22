# Configuration & Reference (`dsh-policy-ledger`)

`dsh-policy-ledger` has no Schemastery plugin configuration keys; `cordis.patch.yml` inserts a single plugin row (`id: dsh-policy-ledger`). Runtime behavior is controlled via environment variables.

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `DSH_TRUST_HOME` | `$DSH_HOME/storages/dsh-policy-ledger` | Root directory for redacted incident bundles (`bundles/*.zip`) and `install_probe` write checks (falls back to `<cwd>/storages/dsh-policy-ledger` when `DSH_HOME` is unset) |
| `DSH_TRUST_INPUT_ROOTS` | Host process `cwd` | Allowed root directories for `.tgz` tarballs and install logs (separated by `;` on Windows, `:` on POSIX); paths outside these roots fail with `E_TRUST_PATH_NOT_ALLOWED` |
| `DSH_HOME` | Injected by host | Storage root fallback when `DSH_TRUST_HOME` is unset; snapshots and incidents persist in the `trust` storage domain (`snapshots` and `incidents` tables) |

## Hard Limits

| Limit | Value | Behavior |
| --- | --- | --- |
| Max `.tgz` input size | `8 MiB` | Rejected before reading into memory with `E_TRUST_ARCHIVE_LIMIT` |
| Max decompressed size | `32 MiB` | Aborts gzip decompression on limit |
| Max tar entry count | `5000` | Rejected with `E_TRUST_TARBALL_LIMIT` |
| Bundle output path | `<DSH_TRUST_HOME>/bundles/<incident>-<sha12>.zip` | Contains `incident.json`, `log.redacted.txt`, `manifest.json` |

## Registered Tools (9 Tools)

| Tool | Risk | Purpose |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Parse local `.tgz` in memory and extract capabilities + R0–R3 risk |
| `trust_diff` | R0 | Compare two saved capability snapshots for additions, removals, and risk escalations |
| `trust_assert_tarball` | R0 | Re-read a tarball and assert package, risk, and capabilities against a saved snapshot (`pass`/`missing`/`extra`/`changed`) |
| `trust_assert` | R0 | Deprecated alias for `trust_assert_tarball` |
| `install_diagnose` | R0 | Classify install logs into `resolve`/`fetch`/`extract`/`link`/`build`/`activate`/`unknown` with `error_code`, `root_cause`, 3 `actions`, and `confidence` |
| `install_probe` | R0 | Check free disk space, write permissions, proxy env, `node`/`pnpm` versions, and optional registry ping (`network: true`, 5 s timeout) |
| `install_bundle` | R1 | Write redacted incident evidence ZIP (scrubbing `token`, `secret`, `password`, `api_key` values to `<redacted>`) |
| `trust_risk_report` | R0 | Break down risk score per factor (`bundle`/`client`/`bin` = 1; `build_scripts`/`outbound_hosts`/`cred_refs` = 2) |
| `trust_risk_matrix` | R0 | Fleet summary by R0–R3 count, highest level, and packages needing review |
