# Changelog

## [Unreleased]

## [0.3.16] - 2027-01-02

- Docs: standardize the 11-language READMEs, market docs, and documentation gate.
- Release: patch version bump.

## [0.3.15] - 2026-12-27

- Compatibility: support DeepSeek Harness `0.4.0-rc.1` and Node `>=24.9.0 <25 || >=26.13.1`.

## [0.3.14] - 2026-12-24

- Compatibility: align with DeepSeek Harness 0.4.0-alpha.1 (`dsh-v0.4.0-alpha.1`); refresh devDependencies/toolchain pins, append-only peer/engines clauses, and the five-language README verification stamps.

## [0.3.13] - 2026-12-23

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.3.12] - 2026-12-21

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.3.11] - 2026-12-18

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.4 and refresh the README verification stamps; devDependencies/toolchain pins are aligned to 0.3.0-rc.4 (engines.dsh/peers only append >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.3.10] - 2026-12-15

### Fixed

- Security, correctness, documentation, and DSH 0.3.x compatibility fixes from the 2026-12-14 audit; peer dependencies and docs aligned to the 0.3 line.

## [0.3.9] - 2026-12-13

### Changed

- Docs: the five-language README hero is now a **real tool-result-card screenshot** instead of an illustrative banner — `docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png`, captured with Playwright from the live DeepSeek Harness `dsh-v0.3.0-rc.1` Web UI rendering a fixture session whose tool results are this plugin's genuine `trust_capability_snapshot` / `trust_assert_tarball` / `install_diagnose` output on the shipped synthetic tarball and install log (@synthetic/widget@1.0.0, risk R2, 3 declared capabilities; tarball vs snapshot recheck ok, 3 rows; E_TRUST_LINK_EACCES, stage=link, confidence=0.90). `capture.json` (new) and `screenshots.json` record the capture as `real: true` together with the session fixture, generation command, selectors, assertions and sha256. README version lines synced to 0.3.9. Generated banner/flow/demo images stay in docs/assets. No code/API change.

## [0.3.8] - 2026-12-13

### Fixed

- Docs: sync the five-language README version lines with `package.json` (0.3.8); the Spanish, Portuguese and Hindi translations had no version line and zh/en still said 0.3.7.

### Changed

- Docs structure: added the canonical PerryLink family table where missing, made relative image URLs absolute (raw.githubusercontent.com), and added a compatibility section where absent. No code/API change.

## [0.3.7] - 2026-12-13

### Changed

- Image assets are now labelled as **Illustrative mockup** (frames rendered from real command output, not screenshots): README captions/alt text were corrected, and `capture.json`/`screenshots.json` record the illustrative flag. No code/API change.

## [0.3.6] - 2026-12-13

### Changed

- README language filenames switched from `README.<lang>.md` to `README-<lang>.md` so the npm package page selects `README.md` (npm takes the alphabetically last `README*` file). Five-language switch links, `package.json#files`, and packaging checks were updated accordingly. No code/API change.

## [0.3.5] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-rc.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.3.4] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-alpha.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-alpha.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.3.3] - 2026-12-05

- Compatibility: declare DeepSeek Harness 0.2.3-alpha.4 support (>=0.2.3-0 <0.3.0-0 in engines.dsh and every @deepseek-ai/dsh-* peer range) and refresh README verification stamps.

## [0.3.2] - 2026-11-22

### Changed

- Marketplace display metadata: icon, localized title/description, author.

## [0.3.1] - 2026-11-22

- Compatibility: declare DeepSeek Harness 0.2.3-alpha.1 support (>=0.2.3-0 <0.3.0-0 in engines.dsh and every @deepseek-ai/dsh-* peer range) and refresh README verification stamps.

## [0.3.0] — 2026-11-13

### Breaking

- **Tool names now use underscores instead of dots.** The provider validates
  every `tools[].name` against `^[a-zA-Z0-9_-]+$`; a dotted name makes it
  reject the whole `tools` array (`Invalid 'tools[N].name'`), so the plugin
  registered but no request carrying the tools could succeed. Every tool was
  renamed by writing the namespace separator as `_` instead of `.`:

  - `trust` + `.` + `capability_snapshot` → `trust_capability_snapshot`
  - `trust` + `.` + `diff` → `trust_diff`
  - `trust` + `.` + `assert_tarball` → `trust_assert_tarball`
  - `trust` + `.` + `assert` (deprecated alias) → `trust_assert` (still deprecated)
  - `install` + `.` + `diagnose` → `install_diagnose`
  - `install` + `.` + `probe` → `install_probe`
  - `install` + `.` + `bundle` → `install_bundle`
  - `trust` + `.` + `risk_report` → `trust_risk_report`
  - `trust` + `.` + `risk_matrix` → `trust_risk_matrix`

  Dotted aliases cannot be put on the wire, so no compatibility alias is kept:
  callers must migrate prompts, saved calls and permission rules to the
  underscore names. Tool names are covered by the 0.2.0 compatibility promise,
  so this breaking change is the 0.3.0 minor bump.
- Added `test/tool-name-wire.test.mjs`: every registered tool name must match
  `^[a-zA-Z0-9_-]+$`, contain no dot, stay in the `trust_` / `install_`
  namespace and be unique across the nine registered tools.
- README (five languages), `TROUBLESHOOTING.md`, `APPROVAL-AND-EVIDENCE.md`,
  `PUBLISH-STATUS.md`, `BUILD-LOG.md`, `BUILD-PLAN-03.md`, the generated hero
  and flow artwork, the quickstart runner, the acceptance script and the
  source/tests were updated with the rename.

## [0.2.0] — 2026-11-03

### Stable

- First non-alpha release: tool names and the CLI surface are covered by a
  compatibility promise (breaking changes require a minor bump).
- Ships a quickstart sample, a one-line prompt, a permission block and real captures.

## [0.2.0-alpha.14] — 2026-11-01

### Security / Fixes

- Release configuration hardening: wider host peer range and a build step before publish.


### Added

- `trust_risk_matrix`: fleet-level risk view over named snapshots — counts per R0-R3, the highest level and the R2/R3 names to review. Read-only. Verified by `node --test test/*.test.mjs` (10/10).

## [0.2.0] — 2026-11-01

### Added

- `trust_risk_report`: per-factor risk explanation (bundle/client/binary +1, build script/outbound host/credential reference +2) with the R0-R3 verdict; `riskFromCaps` now delegates to the same breakdown. Read-only. Verified by `node --test test/*.test.mjs` (7/7).

## [0.2.0-alpha.9] — 2026-11-01

### Changed

- Documentation: five-language fixture/acceptance links now resolve on npm; added specific related-checker/tool links.
- Marketplace metadata: taxonomy category, archetype, domains and status; docs page now shows the same.
- Added a real terminal hero (and GIF for the active docs set) plus `TROUBLESHOOTING.md`.

All notable changes to `dsh-policy-ledger` are documented here. The format follows Keep a Changelog; this project uses alpha versions.

## [0.2.0-alpha.8] — 2026-11-01

### Added

- Five-language READMEs: English, 简体中文, Español, Português, हिन्दी.
- Local workflow SVG at `docs/assets/dsh-policy-ledger-flow.svg`.
- Family cross-links (domain index, checker family, `perrylink-dsh-kit`), compatibility, permissions, and related-work sections.
- Standard repository files: `SECURITY.md`, `PRIVACY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, and `icon.svg`.

### Changed

- README aligned with the PerryLink DSH checker/plugin family style; package remains public/synthetic, alpha, not GA.

## [Earlier]

Earlier alpha builds are available from npm and GitHub Releases; this file starts at the family-standard documentation wave.
