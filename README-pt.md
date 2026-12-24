# dsh-policy-ledger

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[English](README-en.md) | [简体中文](README.md) | Português

**Verificador de instalação somente leitura e livro-razão de confiança para DeepSeek Harness — extrai capacidades declaradas e risco R0–R3 de arquivos `.tgz` locais em memória, valida consistência de snapshots e diagnostica logs de instalação.**

![dsh-policy-ledger real tool card rendered in the DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

<!-- automd:compat -->
DSH `>=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · In-memory parser · Read-only default
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> Downloads acumulados no npm: **5,844** (2026-10-31 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-10-31:2026-12-21/dsh-policy-ledger); contagem bruta do npm incl. CI/espelhos/bots)
<!-- /automd:npm-downloads -->

## Visão geral

`dsh-policy-ledger` inspeciona pacotes de terceiros do DeepSeek Harness (DSH) antes da instalação sem executar código do pacote nem extrair tarballs em disco. Ele analisa arquivos `.tgz` locais em memória para extrair ferramentas declaradas, entradas bundle/client/bin/skill, scripts de build, hosts de saída e referências de credenciais, pontuando cada pacote de `R0` a `R3`.

Quando uma instalação falha, `install_diagnose` atribui logs brutos a `resolve`, `fetch`, `extract`, `link`, `build`, `activate` ou `unknown` com código de erro, causa raiz, três próximas ações práticas e confiança — e `install_bundle` exporta um ZIP de evidências redigido.

## Início rápido

Instale o plugin no seu perfil DeepSeek Harness:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Verifique o registro e execute o início rápido sintético incluído:

```bash
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
node samples/quickstart/run.mjs
```

Em seguida, peça ao seu agente DSH para executar um snapshot de capacidades, verificação de tarball e diagnóstico de log de instalação na amostra incluída.

## Recursos principais

- **Snapshots de capacidades em memória (`trust_capability_snapshot`)**: Extrai `name`, `version`, `integrity`, `risk`, `caps`, `tool_names`, `outbound_hosts`, `cred_refs`, `build_scripts` e `unknowns` sem tocar no disco nem executar código.
- **Pontuação determinística R0–R3 (`trust_risk_report` / `trust_risk_matrix`)**: Pontua bundle/client/bin (`+1` cada) e scripts de build/hosts de saída/referências de credenciais (`+2` cada) em `R0`–`R3`, além de matrizes de risco para toda a frota.
- **Diff de snapshots e verificação de tarball (`trust_diff` / `trust_assert_tarball`)**: Rastreia capacidades adicionadas/removidas e escaladas de risco entre snapshots, e relê tarballs para afirmar `pass` / `missing` / `extra` / `changed` sem falsos positivos.
- **Atribuição de log de instalação e sonda de ambiente (`install_diagnose` / `install_probe`)**: Classifica falhas por estágio com causas raiz e três ações; verifica disco, permissões de gravação, variáveis de proxy, `node`/`pnpm` e um ping opcional de 5 s no registro (`network: true`).
- **ZIP de evidências redigido (`install_bundle`, gravação local R1)**: Substitui valores de `token`, `secret`, `password` e `api_key` por `<redacted>` e empacota `incident.json`, `log.redacted.txt` e `manifest.json` com hashes SHA-256.

## Como funciona

![dsh-policy-ledger capability ledger and install-log architecture](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Livro-razão de capacidades**: Analisa arquivos `.tgz` em memória com `fflate` sob limites rigorosos de tamanho/entradas (`8 MiB` de entrada, `32 MiB` descompactado, `5000` entradas) e persiste snapshots deduplicados no domínio de armazenamento `trust` do host.
2. **Livro-razão de incidentes**: Classifica logs de instalação em estágios de falha e armazena registros de incidentes.
3. **Reconciliação e exportação de evidências**: Executa `trust_diff` / `trust_assert_tarball` contra snapshots armazenados ou gera pacotes ZIP redigidos para compartilhamento.

![dsh-policy-ledger quickstart real CLI output](docs/assets/quickstart.png)

## Comandos, ferramentas e interface

`dsh-policy-ledger` registra nove ferramentas de agente (incluindo um alias obsoleto) e fornece a CLI `dsh-policy-ledger`:

| Ferramenta | Risco | Finalidade |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Analisar `.tgz` local em memória e registrar capacidades declaradas + risco R0–R3 |
| `trust_diff` | R0 | Comparar dois snapshots salvos quanto a mudanças de capacidades e escaladas de risco |
| `trust_assert_tarball` / `trust_assert` | R0 | Reler `.tgz` e validar consistência contra um snapshot (`trust_assert` é um alias obsoleto) |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Detalhar fatores de risco ou resumir a distribuição R0–R3 da frota |
| `install_diagnose` / `install_probe` | R0 | Diagnosticar logs de instalação por estágio e sondar o ambiente local (ping de rede opcional) |
| `install_bundle` | R1 | Gravar ZIP de incidente redigido em `$DSH_TRUST_HOME/bundles/` |

Variáveis de ambiente completas, limites rígidos e detalhes das ferramentas estão em [docs/configuration.md](docs/configuration.md).

## Configuração

Nenhuma chave de configuração Schemastery é necessária; `cordis.patch.yml` insere uma única linha. Os caminhos de execução são regidos por três variáveis de ambiente (veja [docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: Diretório raiz para `bundles/*.zip` e verificações de escrita da sonda (padrão `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: Diretórios raiz permitidos para entradas `.tgz` e logs (padrão `cwd` do host; caminhos fora da raiz falham com `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: Fallback da raiz de armazenamento do host.

## Limites de segurança, permissões e limitações conhecidas

- **Zero execução de pacotes-alvo**: Analisa tarballs puramente em memória sem extrair para disco nem executar scripts de instalação.
- **Proteção contra bombas de arquivo**: Impõe limites de `8 MiB` `.tgz`, `32 MiB` descompactados e `5000` entradas (`E_TRUST_ARCHIVE_LIMIT` / `E_TRUST_TARBALL_LIMIT`).
- **Sinal diagnóstico, não certificação de segurança**: R0–R3 reflete apenas superfícies declaradas e não atua como porta de bloqueio.
- **Status alfa**: Validado via fixtures sintéticos e `pnpm gate:sku03` / `ACCEPTANCE.csv`.

## Compatibilidade

- **DeepSeek Harness**: `>=0.4.0-alpha.1 <0.5.0-0`
- **Node.js**: `>=24.9.0 <25`
- **Dependências de execução**: `fflate`, `zod`

## Extensões e uso avançado

- **Restringir raízes verificáveis**: Defina explicitamente `DSH_TRUST_INPUT_ROOTS` (`;` no Windows, `:` em POSIX) para confinar leituras de tarballs e logs a diretórios aprovados.
- **Solução de problemas**: Consulte [TROUBLESHOOTING.md](TROUBLESHOOTING.md) para passos de recuperação de instalação e permissões.

## Perguntas frequentes

**O `dsh-policy-ledger` bloqueia ou repara automaticamente instalações com falha?**
Não. Ele é um livro-razão somente leitura de diagnóstico e confiança (apenas `install_bundle` grava ZIPs locais redigidos); nunca altera tarballs nem impõe portas de política em execução.

**O `install_probe` faz requisições de rede por padrão?**
Não. A conectividade de rede é verificada somente quando você passa explicitamente `network: true` (tempo limite de 5 segundos).

**Como isso se relaciona com `dsh-install-audit` e `dsh-install-ledger`?**
Tanto `dsh-install-audit` quanto `dsh-install-ledger` foram descontinuados em `2026-12-06`; `dsh-policy-ledger` é o sucessor unificado.

## Ecossistema e interoperabilidade

`dsh-policy-ledger` é o plugin unificado de diagnóstico de instalação e livro-razão de confiança da família de plugins PerryLink para DeepSeek Harness. Consulte [docs/family.md](docs/family.md) para o catálogo completo de plugins PerryLink.

## Desenvolvimento e licença

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Licenciado sob a Licença [Apache-2.0](LICENSE).

<!-- automd:footer -->
