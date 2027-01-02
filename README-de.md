# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Schreibgeschützter Installations-Doktor und Vertrauens-Ledger für DeepSeek Harness: analysiert lokale `.tgz`-Pakete im Arbeitsspeicher auf deklarierte Fähigkeiten und R0–R3-Risiken, prüft Snapshots und diagnostiziert Installationsfehler.**

![Echte Tool-Ergebniskarte von dsh-policy-ledger in der DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0` (kompatibel mit `0.4.1-alpha.1` PTC-Standard) · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · In-Memory-Parser · Standardmäßig schreibgeschützt

### Erster Prompt nach der Installation

> Führe mit dem mitgelieferten Beispiel eine Installationsprüfung durch: Welche Fähigkeiten hat das Paket, welche Risikostufe gilt und warum ist diese Logzeile fehlgeschlagen?

## Überblick

`dsh-policy-ledger` prüft Drittanbieter-Plugins für DeepSeek Harness (DSH) vor der Installation schreibgeschützt: Lokale npm-`.tgz`-Archive werden rein im Arbeitsspeicher geparst (ohne Entpacken auf die Festplatte und ohne Codeausführung), um deklarierte Tools, Bundle/Client/Bin/Skill, Build-Skripte, ausgehende Hosts und Credential-Referenzen in eine deterministische R0–R3-Risikostufe zu überführen.

Schlägt eine Installation fehl, ordnet `install_diagnose` das Log den Phasen `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown` zu, liefert Fehlercode, Ursache, drei konkrete Maßnahmen und Konfidenz; `install_bundle` erstellt ein geschwärztes ZIP-Beweispaket.

## Schnellstart

Plugin im DeepSeek-Harness-Profil installieren:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Registrierung prüfen und mitgeliefertes Beispiel ausführen:

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## Kernfunktionen

- **In-Memory-Fähigkeits-Snapshot (`trust_capability_snapshot`)**: extrahiert deklarierte Fähigkeiten und R0–R3-Risiko aus `.tgz` ohne Entpacken oder Codeausführung.
- **Deterministische R0–R3-Risikobewertung (`trust_risk_report` / `trust_risk_matrix`)**: berechnet R0–R3 mit festen Gewichten und erzeugt Flotten-Risikomatrizen.
- **Snapshot-Diff und Tarball-Prüfung (`trust_diff` / `trust_assert_tarball`)**: vergleicht Snapshots oder liest `.tgz` erneut und meldet `pass` / `missing` / `extra` / `changed`.
- **Log-Diagnose und Umgebungs-Probe (`install_diagnose` / `install_probe`)**: ordnet Fehlerphasen zu und prüft die lokale Umgebung (Netzwerktest mit 5 s Timeout nur bei `network: true`).
- **Geschwärztes Beweis-ZIP (`install_bundle`, R1 lokaler Schreibvorgang)**: ersetzt `token` / `secret` / `password` / `api_key` durch `<redacted>` und verpackt ZIP mit SHA-256-`manifest.json`.

## Funktionsweise

![Architektur von Fähigkeits- und Log-Ledger in dsh-policy-ledger](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Fähigkeits-Ledger**: parst `.tgz` per `fflate` im Speicher (Limits: 8 MiB Eingabe / 32 MiB entpackt / 5000 Einträge) und speichert in `snapshots` der `trust`-Domäne.
2. **Vorfall-Ledger**: ordnet Installationslogs der Tabelle `incidents` zu.
3. **Abgleich & Export**: prüft via `trust_diff` / `trust_assert_tarball` oder exportiert ein geschwärztes ZIP.

![Echte Quickstart-Ausgabe von dsh-policy-ledger](docs/assets/quickstart.png)

## Befehle, Tools und Oberfläche

Registriert 9 Agent-Tools und stellt die CLI `dsh-policy-ledger` bereit:

| Tool | Risiko | Zweck |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Parst `.tgz` im Speicher und erzeugt Snapshot + R0–R3-Risiko |
| `trust_diff` | R0 | Vergleicht Fähigkeitsänderungen und Risikoanstieg zweier Snapshots |
| `trust_assert_tarball` / `trust_assert` | R0 | Liest `.tgz` erneut und prüft Snapshot-Konsistenz |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Schlüsselt Risikofaktoren auf oder erzeugt Flottenmatrix |
| `install_diagnose` / `install_probe` | R0 | Phasen-Diagnose von Installationslogs und lokale/optionale Netz-Probe |
| `install_bundle` | R1 | Schreibt geschwärztes Beweis-ZIP (`$DSH_TRUST_HOME/bundles/`) |

Alle Parameter siehe [docs/configuration.md](docs/configuration.md).

## Konfiguration

Keine Schemastery-Konfigurationsschlüssel; drei Umgebungsvariablen steuern die Pfadgrenzen ([docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: Wurzelverzeichnis für `bundles/*.zip` und Schreibprüfung (Standard `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: erlaubte Eingabepfade für `.tgz` und Logs (außerhalb: `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: Fallback-Stammverzeichnis des Hosts.

## Sicherheitsgrenzen, Berechtigungen und Einschränkungen

- **Keine Ausführung von Paketcode**: `.tgz` wird nur im Speicher verarbeitet, ohne `postinstall`.
- **Harte Archiv-Obergrenzen**: `8 MiB` komprimiert (`E_TRUST_ARCHIVE_LIMIT`), `32 MiB` entpackt, `5000` Tar-Einträge (`E_TRUST_TARBALL_LIMIT`).
- **Keine Sicherheitszertifizierung**: R0–R3 basiert auf statischen Deklarationen und ersetzt kein manuelles Audit.

## Kompatibilität

- **DeepSeek Harness**: `>=0.4.0-rc.1 <0.5.0-0` (kompatibel mit `0.4.1-alpha.1` PTC)
- **Node.js**: `^24.22.3 || >=26.13.1`
- **Laufzeitabhängigkeiten**: `fflate`, `zod`

## Erweiterung und Praxis

- Setze `DSH_TRUST_INPUT_ROOTS` in Produktion, um lesbare Verzeichnisse zu begrenzen.
- Häufige Fehlerlösungen stehen in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## FAQ

**Blockiert oder repariert das Plugin fehlgeschlagene Installationen automatisch?** Nein; es dient rein der schreibgeschützten Diagnose und Buchführung (nur `install_bundle` schreibt geschwärzte ZIPs).

**Nutzt `install_probe` standardmäßig das Netzwerk?** Nein; nur bei explizitem `network: true` (5 s Timeout).

**Verhältnis zu `dsh-install-audit` / `dsh-install-ledger`?** Beide wurden am `2026-12-06` abgekündigt; verwende `dsh-policy-ledger`.

## Ökosystem und Interoperabilität

`dsh-policy-ledger` gehört zur PerryLink-Plugin-Familie für DeepSeek Harness. Gesamtkatalog unter [docs/family.md](docs/family.md).

## Entwicklung und Lizenz

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Lizenz: [Apache-2.0](LICENSE).
