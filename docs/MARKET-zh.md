# 安装诊断与信任账本（dsh-policy-ledger）

在安装第三方 DeepSeek Harness 插件前先做一次只读体检：纯内存解析本地 `.tgz` 抽取声明能力与 R0–R3 风险，逐项断言快照一致性，并将安装失败日志归因到具体阶段与修复动作。

## 核心价值

- **纯内存体检、不落盘不执行**：基于 `fflate` 在内存中解析 `.tgz`（8 MiB 输入 / 32 MiB 解压 / 5000 条目硬上限），绝不触发 `postinstall` 或包内脚本。
- **确定性 R0–R3 风险与对账**：提供 `trust_capability_snapshot`、`trust_diff`、`trust_assert_tarball`、`trust_risk_report`、`trust_risk_matrix`，清晰识别能力增删与风险升级。
- **失败日志归因与脱敏证据包**：`install_diagnose` 定位 `resolve` / `fetch` / `extract` / `link` / `build` / `activate` 阶段并给出三条修复动作；`install_bundle` 自动脱敏敏感键值并生成带 SHA-256 清单的 ZIP 证据包。

## 快速上手

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

装完后直接问一句：

> 帮我用自带样例做一次安装体检：这个包有什么能力、风险几级、装失败的那行日志是什么原因？

## 安全边界与兼容性

- **边界**：默认只读（仅 `install_bundle` 向 `$DSH_TRUST_HOME/bundles/` 写入脱敏 ZIP）；通过 `DSH_TRUST_INPUT_ROOTS` 限定可扫描目录；`install_probe` 默认不联网（仅显式传 `network: true` 时做 5 秒超时检测）。
- **兼容性**：DSH `>=0.4.0-rc.1 <0.5.0-0`（兼容 `0.4.1-alpha.1` PTC 默认模式）· Node `^24.22.3 || >=26.13.1` · Apache-2.0。
