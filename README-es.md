# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Doctor de instalación de solo lectura y libro mayor de confianza para DeepSeek Harness: analiza `.tgz` locales en memoria para extraer capacidades declaradas y riesgo R0–R3, verifica instantáneas y diagnostica registros de fallo.**

![Tarjeta real de herramienta dsh-policy-ledger en DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0` (compatible con modo PTC predeterminado `0.4.1-alpha.1`) · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · Análisis en memoria · Solo lectura por defecto

### Primer mensaje tras instalar

> Ejecuta un chequeo de instalación con la muestra incluida: ¿qué capacidades declara este paquete, cuál es su nivel de riesgo y por qué falló esa línea del registro?

## Descripción

`dsh-policy-ledger` realiza una revisión de solo lectura antes de instalar complementos de terceros en DeepSeek Harness (DSH): analiza `.tgz` locales de npm en memoria (sin extraer a disco ni ejecutar código del paquete), extrae herramientas, bundle/client/bin/skill, scripts de compilación, hosts salientes y referencias de credenciales, y calcula un nivel de riesgo determinista R0–R3.

Cuando una instalación falla, `install_diagnose` atribuye el registro a las fases `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown`, devuelve código de error, causa raíz, tres acciones concretas y nivel de confianza, y permite exportar un ZIP de evidencias redactado mediante `install_bundle`.

## Inicio rápido

Instala el complemento en tu perfil de DeepSeek Harness:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Verifica el registro y ejecuta la muestra sintética incluida:

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## Capacidades principales

- **Instantánea de capacidades en memoria (`trust_capability_snapshot`)**: extrae metadatos, capacidades y riesgo R0–R3 desde `.tgz` sin descomprimir en disco ni ejecutar código.
- **Evaluación determinista R0–R3 (`trust_risk_report` / `trust_risk_matrix`)**: calcula pesos fijos R0–R3 y genera matrices de riesgo multi-paquete.
- **Comparación y verificación de tarball (`trust_diff` / `trust_assert_tarball`)**: detecta cambios entre instantáneas y revalida `.tgz` marcando `pass` / `missing` / `extra` / `changed`.
- **Diagnóstico de registros y sonda (`install_diagnose` / `install_probe`)**: atribuye errores por fase y comprueba disco, permisos y versiones (solo consulta la red con `network: true` y 5 s de límite).
- **Paquete de evidencias redactado (`install_bundle`, escritura local R1)**: reemplaza `token` / `secret` / `password` / `api_key` por `<redacted>` y genera ZIP con `manifest.json` SHA-256.

## Cómo funciona

![Arquitectura de libro de capacidades y registros de dsh-policy-ledger](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Libro de capacidades**: analiza `.tgz` en memoria con `fflate` (límites de 8 MiB entrada / 32 MiB descomprimido / 5000 entradas) y guarda en la tabla `snapshots` del dominio `trust`.
2. **Libro de incidentes**: clasifica registros de instalación en la tabla `incidents`.
3. **Conciliación y exportación**: valida con `trust_diff` / `trust_assert_tarball` o exporta ZIP redactado.

![Salida real de quickstart de dsh-policy-ledger](docs/assets/quickstart.png)

## Comandos, herramientas e interfaz

Registra 9 herramientas de agente e incluye la CLI `dsh-policy-ledger`:

| Herramienta | Riesgo | Propósito |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Analiza `.tgz` en memoria y genera instantánea y riesgo R0–R3 |
| `trust_diff` | R0 | Compara cambios de capacidades y escalado de riesgo entre dos instantáneas |
| `trust_assert_tarball` / `trust_assert` | R0 | Relee `.tgz` y verifica consistencia contra una instantánea |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Desglosa factores de riesgo o crea matriz R0–R3 de flota |
| `install_diagnose` / `install_probe` | R0 | Diagnóstico por fase de instalación y sonda local/red opcional |
| `install_bundle` | R1 | Escribe ZIP redactado de evidencias (`$DSH_TRUST_HOME/bundles/`) |

Consulta todos los parámetros en [docs/configuration.md](docs/configuration.md).

## Configuración

Sin claves Schemastery; los límites de ruta se controlan mediante tres variables de entorno ([docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: directorio raíz para `bundles/*.zip` y comprobación de escritura (por defecto `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: raíces permitidas para leer `.tgz` y registros (fuera de rango devuelve `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: ruta raíz de respaldo del host.

## Límites de seguridad, permisos y restricciones conocidas

- **Sin ejecución de código objetivo**: `.tgz` se procesa en memoria y nunca dispara `postinstall`.
- **Límites anti-bomba de archivo**: máximo `8 MiB` comprimido (`E_TRUST_ARCHIVE_LIMIT`), `32 MiB` descomprimido y `5000` entradas tar (`E_TRUST_TARBALL_LIMIT`).
- **No es auditoría ni bloqueo automático**: R0–R3 refleja señales estáticas declaradas y no sustituye una revisión manual.

## Compatibilidad

- **DeepSeek Harness**: `>=0.4.0-rc.1 <0.5.0-0` (compatible con `0.4.1-alpha.1` PTC)
- **Node.js**: `^24.22.3 || >=26.13.1`
- **Dependencias en ejecución**: `fflate`, `zod`

## Uso avanzado

- Define `DSH_TRUST_INPUT_ROOTS` en producción para acotar los directorios analizables.
- Consulta [TROUBLESHOOTING.md](TROUBLESHOOTING.md) para fallos frecuentes.

## Preguntas frecuentes

**¿Bloquea o repara instalaciones automáticamente?** No; es una herramienta de diagnóstico de solo lectura y libro mayor (solo `install_bundle` escribe ZIP redactados).

**¿`install_probe` accede a Internet por defecto?** No; solo ejecuta una sonda de 5 s si se pasa `network: true`.

**¿Relación con `dsh-install-audit` / `dsh-install-ledger`?** Ambos quedaron obsoletos el `2026-12-06`; usa `dsh-policy-ledger`.

## Ecosistema e interoperabilidad

`dsh-policy-ledger` forma parte de la familia de complementos PerryLink para DeepSeek Harness. Catálogo completo en [docs/family.md](docs/family.md).

## Desarrollo y licencia

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Licencia: [Apache-2.0](LICENSE).
