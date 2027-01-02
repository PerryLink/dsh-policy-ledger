# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Docteur d'installation en lecture seule et registre de confiance pour DeepSeek Harness : analyse les `.tgz` locaux en mémoire pour extraire capacités déclarées et risque R0–R3, vérifie les instantanés et diagnostique les journaux d'échec.**

![Carte réelle d'outil dsh-policy-ledger dans DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0` (compatible mode PTC par défaut `0.4.1-alpha.1`) · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · Analyse en mémoire · Lecture seule par défaut

### Première question après installation

> Fais un diagnostic d'installation avec l'échantillon fourni : quelles capacités ce paquet déclare-t-il, quel est son niveau de risque et pourquoi cette ligne de journal a-t-elle échoué ?

## Présentation

`dsh-policy-ledger` inspecte en lecture seule les plugins tiers DeepSeek Harness (DSH) avant installation : il analyse les archives `.tgz` locales entièrement en mémoire (sans extraction sur disque ni exécution de code), extrait les outils, bundle/client/bin/skill, scripts de build, hôtes sortants et références d'identifiants, et calcule un niveau de risque déterministe R0–R3.

En cas d'échec d'installation, `install_diagnose` attribue le journal aux phases `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown`, retourne un code d'erreur, la cause racine, trois actions concrètes et un indice de confiance, et `install_bundle` génère un ZIP de preuves anonymisé.

## Démarrage rapide

Installez le plugin dans votre profil DeepSeek Harness :

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Vérifiez l'enregistrement et lancez l'échantillon fourni :

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## Fonctionnalités clés

- **Instantané de capacités en mémoire (`trust_capability_snapshot`)** : extrait les capacités déclarées et le risque R0–R3 d'un `.tgz` sans écriture disque ni exécution.
- **Évaluation déterministe R0–R3 (`trust_risk_report` / `trust_risk_matrix`)** : calcule R0–R3 selon des poids fixes et produit une matrice de risque multi-paquets.
- **Comparaison et assertion de tarball (`trust_diff` / `trust_assert_tarball`)** : compare deux instantanés ou relit `.tgz` en marquant `pass` / `missing` / `extra` / `changed`.
- **Diagnostic de journaux et sonde (`install_diagnose` / `install_probe`)** : identifie la phase d'échec et vérifie l'environnement local (test réseau de 5 s uniquement si `network: true`).
- **Archive de preuves anonymisée (`install_bundle`, écriture locale R1)** : remplace `token` / `secret` / `password` / `api_key` par `<redacted>` et crée un ZIP avec `manifest.json` SHA-256.

## Fonctionnement

![Architecture du registre de capacités et de journaux dsh-policy-ledger](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Registre de capacités** : analyse `.tgz` en mémoire via `fflate` (limites 8 Mio entrée / 32 Mio extrait / 5000 entrées) et enregistre dans la table `snapshots` du domaine `trust`.
2. **Registre d'incidents** : classe les journaux d'échec dans `incidents`.
3. **Vérification et export** : contrôle via `trust_diff` / `trust_assert_tarball` ou export ZIP anonymisé.

![Sortie réelle quickstart de dsh-policy-ledger](docs/assets/quickstart.png)

## Commandes, outils et interface

Enregistre 9 outils d'agent et fournit la CLI `dsh-policy-ledger` :

| Outil | Risque | Rôle |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Analyse `.tgz` en mémoire et produit instantané + risque R0–R3 |
| `trust_diff` | R0 | Compare les changements de capacités et l'élévation de risque |
| `trust_assert_tarball` / `trust_assert` | R0 | Relit `.tgz` et vérifie la cohérence avec l'instantané |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Détaille les facteurs de risque ou génère une matrice R0–R3 |
| `install_diagnose` / `install_probe` | R0 | Diagnostic par phase et sonde locale/réseau optionnelle |
| `install_bundle` | R1 | Écrit un ZIP de preuves anonymisé (`$DSH_TRUST_HOME/bundles/`) |

Détails complets dans [docs/configuration.md](docs/configuration.md).

## Configuration

Aucune clé Schemastery ; trois variables d'environnement encadrent les chemins ([docs/configuration.md](docs/configuration.md)) :

- `DSH_TRUST_HOME` : racine pour `bundles/*.zip` et test d'écriture (par défaut `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS` : racines autorisées pour lire `.tgz` et journaux (hors limite : `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME` : racine de repli du stockage hôte.

## Limites de sécurité, permissions et restrictions

- **Aucune exécution du paquet cible** : `.tgz` est lu en mémoire, sans `postinstall`.
- **Plafonds anti-bombe d'archive** : `8 Mio` compressé (`E_TRUST_ARCHIVE_LIMIT`), `32 Mio` extrait, `5000` entrées tar (`E_TRUST_TARBALL_LIMIT`).
- **Pas une certification ni un blocage automatique** : R0–R3 reflète des signaux statiques et ne remplace pas un audit manuel.

## Compatibilité

- **DeepSeek Harness** : `>=0.4.0-rc.1 <0.5.0-0` (compatible `0.4.1-alpha.1` PTC)
- **Node.js** : `^24.22.3 || >=26.13.1`
- **Dépendances d'exécution** : `fflate`, `zod`

## Utilisation avancée

- Configurez `DSH_TRUST_INPUT_ROOTS` en production pour restreindre les répertoires scannables.
- Voir [TROUBLESHOOTING.md](TROUBLESHOOTING.md) pour les erreurs courantes.

## FAQ

**Bloque-t-il ou répare-t-il automatiquement un plugin en échec ?** Non ; il reste un outil de diagnostic en lecture seule et registre de confiance (seul `install_bundle` écrit un ZIP anonymisé).

**`install_probe` utilise-t-il le réseau par défaut ?** Non ; uniquement si `network: true` est passé (délai de 5 s).

**Lien avec `dsh-install-audit` / `dsh-install-ledger` ?** Dépréciés le `2026-12-06` ; utilisez `dsh-policy-ledger`.

## Écosystème et interopérabilité

`dsh-policy-ledger` fait partie de la famille de plugins PerryLink pour DeepSeek Harness. Catalogue complet dans [docs/family.md](docs/family.md).

## Développement et licence

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Licence : [Apache-2.0](LICENSE).
