# dsh-policy-ledger

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**面向 DeepSeek Harness 的只读安装体检与信任账本插件——安装前从本地 `.tgz` 抽取声明能力与 R0–R3 风险，逐条断言快照一致性，并将安装失败日志精准归因到阶段与修复动作。**

![dsh-policy-ledger 在 DeepSeek Harness Web UI 中的真实工具结果卡片](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

<!-- automd:compat -->
DSH `>=0.4.0-rc.1 <0.5.0-0`（兼容 `0.4.1-alpha.1` PTC 默认模式） · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · 内存解析 · 默认只读
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm 累计下载量：**5,844**（2026-10-31 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-10-31:2026-12-21/dsh-policy-ledger)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->


### 装完后第一句试试

> 帮我用自带样例做一次安装体检：这个包有什么能力、风险几级、装失败的那行日志是什么原因？

## 简介

`dsh-policy-ledger` 在安装第三方 DeepSeek Harness（DSH）插件前完成只读体检：纯内存解析本地 npm `.tgz`（不解压落盘、不执行包内代码），抽取声明的 tools、bundle/client/bin/skill、构建脚本、出站主机与凭据引用并按固定规则折算为 R0–R3 风险等级。

当安装过程失败时，`install_diagnose` 可将原始日志归因到 `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown` 阶段，返回错误码、根因、三条可执行动作与置信度，并支持通过 `install_bundle` 生成脱敏后的事件证据 ZIP 包。

## 快速上手

在 DeepSeek Harness Profile 中安装插件：

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

验证注册并运行随包合成样例（能力快照 → tarball 断言 → 风险拆分 → 日志归因 → 车队风险矩阵）：

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

在 DSH 对话中可直接输入：

```text
帮我用自带样例做一次安装体检：这个包有什么能力、风险几级、装失败的那行日志是什么原因？
```


### 从 DSH Desktop 市场安装

所有 PerryLink 插件均可在 DSH Desktop 内置市场中浏览：**市场 → 来源 → 添加来源 → 粘贴** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **→ 选中**。安装仍需通过市场的 npm 身份校验与你的确认。

## 核心能力

- **纯内存能力快照（`trust_capability_snapshot`）**：从 `.tgz` 抽取 `name`、`version`、`integrity`、`risk`、`caps`、`tool_names`、`outbound_hosts`、`cred_refs`、`build_scripts` 与 `unknowns`，不落盘且不执行包内代码。
- **确定性 R0–R3 风险评估（`trust_risk_report` / `trust_risk_matrix`）**：按固定权重（bundle/client/bin 各 1 分，构建脚本/出站主机/凭据引用各 2 分）折算 R0–R3，并输出多包车队风险矩阵。
- **快照对比与 tarball 断言（`trust_diff` / `trust_assert_tarball`）**：对比两次快照的能力增删与风险升级，或重读 `.tgz` 逐项断言 `pass` / `missing` / `extra` / `changed`（绝不把不一致当作通过）。
- **安装日志归因与环境探针（`install_diagnose` / `install_probe`）**：将失败日志映射到具体安装阶段与三条修复建议；探针检查磁盘、权限、代理与 `node`/`pnpm` 版本，仅在显式传 `network: true` 时执行 5 秒超时 registry 连通性检测。
- **脱敏事件证据包（`install_bundle`，R1 本地写）**：自动将日志中的 `token` / `secret` / `password` / `api_key` 值替换为 `<redacted>`，打包 `incident.json`、`log.redacted.txt` 与含 SHA-256 的 `manifest.json`。

## 工作原理

![dsh-policy-ledger 能力账与安装日志账结构图](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **能力账（Tarball Snapshot）**：在内存通过 `fflate` 解析 `.tgz`（受 8 MiB 输入 / 32 MiB 解压 / 5000 条目硬上限保护），抽取声明面并写入宿主 `trust` 存储域的 `snapshots` 表。
2. **日志账（Install Incidents）**：解析安装日志定位失败阶段与根因，写入 `incidents` 表。
3. **对账与证据导出**：基于 `trust` 存储域执行 `trust_diff` / `trust_assert_tarball` 对账，或在需要外发排查时写出脱敏 ZIP 证据包。

![dsh-policy-ledger quickstart 真实运行输出](docs/assets/quickstart.png)

## 命令、工具与界面

插件注册 9 个代理工具（含 1 个兼容别名）并提供 `dsh-policy-ledger` CLI 入口：

| 工具名 | 风险等级 | 用途说明 |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | 纯内存解析 `.tgz` 并生成能力快照与 R0–R3 风险 |
| `trust_diff` | R0 | 对比两个已保存快照的能力变更与风险升级 |
| `trust_assert_tarball` / `trust_assert` | R0 | 重读 `.tgz` 与快照逐项断言一致性（`trust_assert` 为弃用别名） |
| `trust_risk_report` / `trust_risk_matrix` | R0 | 拆解单包风险因子或生成车队 R0–R3 风险矩阵 |
| `install_diagnose` / `install_probe` | R0 | 安装日志阶段归因与本机环境/可选连通性探针 |
| `install_bundle` | R1 | 写出脱敏事件证据 ZIP（`$DSH_TRUST_HOME/bundles/`） |

完整参数、环境变量与硬上限表见 [docs/configuration.md](docs/configuration.md)。

## 配置

无 Schemastery 插件配置键，`cordis.patch.yml` 仅声明单行插入；运行时通过三个环境变量控制路径边界（详见 [docs/configuration.md](docs/configuration.md)）：

- `DSH_TRUST_HOME`：证据包 `bundles/*.zip` 与探针写检查根目录（默认 `$DSH_HOME/storages/dsh-policy-ledger`）。
- `DSH_TRUST_INPUT_ROOTS`：允许读取 `.tgz` 与日志的输入根目录列表（默认宿主进程 `cwd`；越界报 `E_TRUST_PATH_NOT_ALLOWED`）。
- `DSH_HOME`：宿主存储根目录回退值。

## 安全边界、权限与已知限制

- **不执行目标包代码**：`.tgz` 解析全部在内存完成，不落盘解压、不触发 `postinstall` 或包内脚本。
- **严格归档防炸弹上限**：单 `.tgz` 上限 `8 MiB`（`E_TRUST_ARCHIVE_LIMIT`）、解压上限 `32 MiB`、tar 条目上限 `5000`（`E_TRUST_TARBALL_LIMIT`）。
- **声明面折算非安全认证**：R0–R3 仅反映包声明面与静态信号，不替代人工代码审计，也不充当自动拦截门禁。
- **验收状态**：当前处于 alpha 阶段，随包提供合成样例与 `pnpm gate:sku03` / `ACCEPTANCE.csv` 门禁。

## 兼容性

- **DeepSeek Harness**：`>=0.4.0-rc.1 <0.5.0-0`（兼容 `0.4.1-alpha.1` PTC 默认模式）
- **Node.js**：`^24.22.3 || >=26.13.1`
- **运行时依赖**：`fflate`、`zod`

## 扩展与进阶

- **限定可扫描目录**：在生产环境显式配置 `DSH_TRUST_INPUT_ROOTS`（Windows 用 `;`、POSIX 用 `:` 分隔），防止工具读取工作区外的任意路径。
- **排查安装报错**：常见安装失败与路径权限排障指南见仓库根目录 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)。

## FAQ

**`dsh-policy-ledger` 会自动拦截或修复安装失败的插件吗？**
不会。插件定位于只读诊断与能力账本（仅 `install_bundle` 写出脱敏证据包），不修改目标 tarball，也不替用户做自动放行或拦截。

**`install_probe` 默认会联网吗？**
不会。仅在显式传入 `network: true` 时才执行一次 5 秒超时的 registry 连通性检测。

**与旧版 `dsh-install-audit` / `dsh-install-ledger` 是什么关系？**
`dsh-install-audit` 与 `dsh-install-ledger` 已于 `2026-12-06` 弃用，新用户统一使用 `dsh-policy-ledger`。

## 生态与互操作

`dsh-policy-ledger` 是 PerryLink DeepSeek Harness 插件家族的统一安装体检与信任账本组件，承接原 `dsh-install-audit` 与 `dsh-install-ledger` 的演进路线。完整的 PerryLink 插件目录见 [docs/family.md](docs/family.md)。

## 开发与许可证

```bash
pnpm install --frozen-lockfile
pnpm run check
```

本项目基于 [Apache-2.0](LICENSE) 许可证开源。

<!-- automd:footer -->
<!-- /automd:footer -->
