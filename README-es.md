# dsh-policy-ledger

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[English](README-en.md) | [简体中文](README.md) | Español

**Doctor de instalación de solo lectura y libro mayor de confianza para DeepSeek Harness: extrae capacidades declaradas y riesgo R0–R3 desde archivos `.tgz` locales en memoria, verifica la coherencia de instantáneas y diagnostica registros de instalación.**

![dsh-policy-ledger real tool card rendered in the DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

<!-- automd:compat -->
DSH `>=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · In-memory parser · Read-only default
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> Descargas acumuladas en npm: **5,844** (2026-10-31 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-10-31:2026-12-21/dsh-policy-ledger); conteo bruto de npm incl. CI/espejos/bots)
<!-- /automd:npm-downloads -->

## Descripción general

`dsh-policy-ledger` inspecciona paquetes de terceros de DeepSeek Harness (DSH) antes de su instalación sin ejecutar código del paquete ni extraer archivos tar al disco. Analiza archivos `.tgz` locales en memoria para extraer herramientas declaradas, entradas bundle/client/bin/skill, scripts de compilación, hosts salientes y referencias de credenciales, puntuando cada paquete de `R0` a `R3`.

Cuando falla una instalación, `install_diagnose` atribuye los registros sin procesar a `resolve`, `fetch`, `extract`, `link`, `build`, `activate` o `unknown` con un código de error, causa raíz, tres pasos siguientes accionables y nivel de confianza; y `install_bundle` exporta un archivo ZIP de evidencias redactado.

## Inicio rápido

Instala el complemento en tu perfil de DeepSeek Harness:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Verifica el registro y ejecuta el inicio rápido sintético incluido:

```bash
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
node samples/quickstart/run.mjs
```

Luego pide a tu agente DSH que ejecute una instantánea de capacidades, una verificación de tarball y un diagnóstico de registro de instalación sobre la muestra incluida.

## Capacidades principales

- **Instantáneas de capacidades en memoria (`trust_capability_snapshot`)**: Extrae `name`, `version`, `integrity`, `risk`, `caps`, `tool_names`, `outbound_hosts`, `cred_refs`, `build_scripts` y `unknowns` sin tocar el disco ni ejecutar código.
- **Puntuación determinista R0–R3 (`trust_risk_report` / `trust_risk_matrix`)**: Puntúa bundle/client/bin (`+1` cada uno) y scripts de compilación/hosts salientes/referencias de credenciales (`+2` cada uno) en `R0`–`R3`, además de matrices de riesgo de toda la flota.
- **Diferencias de instantáneas y verificación de tarball (`trust_diff` / `trust_assert_tarball`)**: Rastrea capacidades añadidas/eliminadas y escaladas de riesgo entre instantáneas, y vuelve a leer los archivos tar para verificar `pass` / `missing` / `extra` / `changed` sin falsos positivos.
- **Atribución de registros de instalación y sonda de entorno (`install_diagnose` / `install_probe`)**: Clasifica fallos por etapa con causas raíz y tres acciones; comprueba disco, permisos de escritura, variables de proxy, `node`/`pnpm` y un ping opcional de 5 s al registro (`network: true`).
- **ZIP de evidencias redactado (`install_bundle`, escritura local R1)**: Reemplaza los valores de `token`, `secret`, `password` y `api_key` por `<redacted>` y empaqueta `incident.json`, `log.redacted.txt` y `manifest.json` con hashes SHA-256.

## Cómo funciona

![dsh-policy-ledger capability ledger and install-log architecture](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Libro mayor de capacidades**: Analiza archivos `.tgz` en memoria con `fflate` bajo límites estrictos de tamaño/entradas (`8 MiB` de entrada, `32 MiB` descomprimido, `5000` entradas) y guarda instantáneas deduplicadas en el dominio de almacenamiento `trust` del host.
2. **Libro mayor de incidentes**: Clasifica registros de instalación en etapas de fallo y almacena registros de incidentes.
3. **Conciliación y exportación de evidencias**: Ejecuta `trust_diff` / `trust_assert_tarball` frente a instantáneas almacenadas o emite paquetes ZIP redactados para compartir.

![dsh-policy-ledger quickstart real CLI output](docs/assets/quickstart.png)

## Comandos, herramientas e interfaz

`dsh-policy-ledger` registra nueve herramientas de agente (incluido un alias obsoleto) y proporciona la CLI `dsh-policy-ledger`:

| Herramienta | Riesgo | Propósito |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Analizar `.tgz` local en memoria y registrar capacidades declaradas + riesgo R0–R3 |
| `trust_diff` | R0 | Comparar dos instantáneas guardadas para detectar cambios de capacidades y escaladas de riesgo |
| `trust_assert_tarball` / `trust_assert` | R0 | Volver a leer `.tgz` y verificar coherencia frente a una instantánea (`trust_assert` es un alias obsoleto) |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Desglosar factores de riesgo o resumir la distribución R0–R3 de la flota |
| `install_diagnose` / `install_probe` | R0 | Diagnosticar registros de instalación por etapa y sondear el entorno local (ping de red opcional) |
| `install_bundle` | R1 | Escribir ZIP de incidente redactado en `$DSH_TRUST_HOME/bundles/` |

Todas las variables de entorno, límites estrictos y detalles de herramientas figuran en [docs/configuration.md](docs/configuration.md).

## Configuración

No se requieren claves de configuración de Schemastery; `cordis.patch.yml` inserta una sola fila. Las rutas de ejecución se controlan mediante tres variables de entorno (consulta [docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: Directorio raíz para `bundles/*.zip` y comprobaciones de escritura de sonda (por defecto `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: Directorios raíz permitidos para entradas `.tgz` y registros (por defecto `cwd` del host; las rutas fuera de raíz fallan con `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: Raíz de almacenamiento de respaldo del host.

## Límites de seguridad, permisos y limitaciones conocidas

- **Cero ejecución de paquetes objetivo**: Analiza archivos tar exclusivamente en memoria sin extraer al disco ni ejecutar scripts de instalación.
- **Protección contra bombas de compresión**: Impone límites de `8 MiB` para `.tgz`, `32 MiB` descomprimidos y `5000` entradas (`E_TRUST_ARCHIVE_LIMIT` / `E_TRUST_TARBALL_LIMIT`).
- **Señal diagnóstica, no certificación de seguridad**: R0–R3 refleja únicamente superficies declaradas y no actúa como compuerta de cumplimiento.
- **Estado alfa**: Validado mediante fixtures sintéticos y `pnpm gate:sku03` / `ACCEPTANCE.csv`.

## Compatibilidad

- **DeepSeek Harness**: `>=0.4.0-alpha.1 <0.5.0-0`
- **Node.js**: `>=24.9.0 <25`
- **Dependencias de ejecución**: `fflate`, `zod`

## Extensiones y uso avanzado

- **Restringir raíces escaneables**: Establece explícitamente `DSH_TRUST_INPUT_ROOTS` (`;` en Windows, `:` en POSIX) para confinar las lecturas de tarballs y registros a directorios aprobados.
- **Solución de problemas**: Consulta [TROUBLESHOOTING.md](TROUBLESHOOTING.md) para pasos de recuperación de instalación y permisos.

## Preguntas frecuentes

**¿Bloquea o repara automáticamente `dsh-policy-ledger` las instalaciones fallidas?**
No. Es un libro mayor de diagnóstico y confianza de solo lectura (solo `install_bundle` escribe ZIP locales redactados); nunca modifica tarballs ni impone compuertas de políticas en ejecución.

**¿Realiza `install_probe` solicitudes de red por defecto?**
No. La conectividad de red se comprueba solo cuando pasas explícitamente `network: true` (tiempo de espera de 5 segundos).

**¿Cómo se relaciona con `dsh-install-audit` y `dsh-install-ledger`?**
Tanto `dsh-install-audit` como `dsh-install-ledger` quedaron obsoletos el `2026-12-06`; `dsh-policy-ledger` es su sucesor unificado.

## Ecosistema e interoperabilidad

`dsh-policy-ledger` es el complemento unificado de diagnóstico de instalación y libro mayor de confianza de la familia de complementos PerryLink para DeepSeek Harness. Consulta [docs/family.md](docs/family.md) para ver el catálogo completo de complementos PerryLink.

## Desarrollo y licencia

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Licenciado bajo la licencia [Apache-2.0](LICENSE).

<!-- automd:footer -->
