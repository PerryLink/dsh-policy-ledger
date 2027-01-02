# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Médico de instalação somente leitura e razão de confiança para DeepSeek Harness: analisa `.tgz` locais em memória para extrair capacidades declaradas e risco R0–R3, valida snapshots e diagnostica logs de falha.**

![Cartão real da ferramenta dsh-policy-ledger na Web UI do DeepSeek Harness](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0` (compatível com modo PTC padrão `0.4.1-alpha.1`) · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · Análise em memória · Somente leitura por padrão

### Primeira pergunta após instalar

> Faça um diagnóstico de instalação usando a amostra incluída: quais capacidades este pacote declara, qual é o nível de risco e por que aquela linha do log falhou?

## Introdução

`dsh-policy-ledger` executa uma inspeção somente leitura antes de instalar plugins de terceiros no DeepSeek Harness (DSH): analisa `.tgz` npm locais totalmente em memória (sem extrair em disco nem executar código do pacote), extrai tools, bundle/client/bin/skill, scripts de build, hosts de saída e referências de credenciais, classificando o risco de forma determinística em R0–R3.

Quando uma instalação falha, `install_diagnose` mapeia o log para `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown`, devolvendo código de erro, causa raiz, três ações corretivas e confiança, além de gerar um ZIP de evidências redigido via `install_bundle`.

## Início rápido

Instale o plugin no seu perfil DeepSeek Harness:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Verifique o registro e execute a amostra sintética incluída:

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## Capacidades principais

- **Snapshot de capacidades em memória (`trust_capability_snapshot`)**: extrai capacidades declaradas e risco R0–R3 de `.tgz` sem gravar em disco nem rodar código.
- **Avaliação determinística R0–R3 (`trust_risk_report` / `trust_risk_matrix`)**: calcula R0–R3 por pesos fixos e gera matriz de risco para múltiplos pacotes.
- **Comparação e asserção de tarball (`trust_diff` / `trust_assert_tarball`)**: compara dois snapshots ou relê `.tgz` verificando `pass` / `missing` / `extra` / `changed`.
- **Diagnóstico de log e sonda (`install_diagnose` / `install_probe`)**: identifica a fase da falha e inspeciona o ambiente local (teste de rede de 5 s apenas com `network: true`).
- **Pacote de evidências redigido (`install_bundle`, escrita local R1)**: mascara `token` / `secret` / `password` / `api_key` como `<redacted>` e empacota ZIP com `manifest.json` SHA-256.

## Como funciona

![Fluxo do razão de capacidades e logs do dsh-policy-ledger](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Razão de capacidades**: analisa `.tgz` em memória via `fflate` (limites de 8 MiB entrada / 32 MiB extraído / 5000 entradas) e grava em `snapshots` no domínio `trust`.
2. **Razão de incidentes**: classifica logs de instalação na tabela `incidents`.
3. **Conciliação e exportação**: valida com `trust_diff` / `trust_assert_tarball` ou exporta ZIP redigido.

![Saída real do quickstart do dsh-policy-ledger](docs/assets/quickstart.png)

## Comandos, ferramentas e interface

Registra 9 ferramentas de agente e oferece a CLI `dsh-policy-ledger`:

| Ferramenta | Risco | Finalidade |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Analisa `.tgz` em memória e gera snapshot e risco R0–R3 |
| `trust_diff` | R0 | Compara alterações de capacidade e elevação de risco entre dois snapshots |
| `trust_assert_tarball` / `trust_assert` | R0 | Relê `.tgz` e valida consistência contra o snapshot |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Detalha fatores de risco ou gera matriz R0–R3 de frota |
| `install_diagnose` / `install_probe` | R0 | Diagnóstico por fase de instalação e sonda local/rede opcional |
| `install_bundle` | R1 | Grava ZIP redigido de evidências (`$DSH_TRUST_HOME/bundles/`) |

Parâmetros completos em [docs/configuration.md](docs/configuration.md).

## Configuração

Sem chaves Schemastery; os limites de caminho são controlados por três variáveis de ambiente ([docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: diretório raiz para `bundles/*.zip` e teste de escrita (padrão `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: raízes permitidas para leitura de `.tgz` e logs (fora do limite retorna `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: diretório raiz de fallback do host.

## Limites de segurança, permissões e restrições conhecidas

- **Não executa código do pacote alvo**: `.tgz` é lido apenas em memória, sem acionar `postinstall`.
- **Limites rígidos contra zip-bomb**: máximo `8 MiB` comprimido (`E_TRUST_ARCHIVE_LIMIT`), `32 MiB` descomprimido e `5000` entradas tar (`E_TRUST_TARBALL_LIMIT`).
- **Não é certificação nem bloqueio automático**: R0–R3 reflete sinais estáticos declarados e não substitui auditoria manual.

## Compatibilidade

- **DeepSeek Harness**: `>=0.4.0-rc.1 <0.5.0-0` (compatível com `0.4.1-alpha.1` PTC)
- **Node.js**: `^24.22.3 || >=26.13.1`
- **Dependências em tempo de execução**: `fflate`, `zod`

## Uso avançado

- Defina `DSH_TRUST_INPUT_ROOTS` em produção para restringir diretórios lidos.
- Veja soluções para falhas comuns em [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Perguntas frequentes

**Ele bloqueia ou corrige plugins com falha automaticamente?** Não; atua como diagnóstico somente leitura e razão de confiança (apenas `install_bundle` grava ZIP redigido).

**`install_probe` acessa a rede por padrão?** Não; apenas com `network: true` explícito (limite de 5 s).

**Relação com `dsh-install-audit` / `dsh-install-ledger`?** Descontinuados em `2026-12-06`; novos usuários devem adotar `dsh-policy-ledger`.

## Ecossistema e interoperabilidade

`dsh-policy-ledger` integra a família PerryLink de plugins DeepSeek Harness. Catálogo completo em [docs/family.md](docs/family.md).

## Desenvolvimento e licença

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Licença: [Apache-2.0](LICENSE).
