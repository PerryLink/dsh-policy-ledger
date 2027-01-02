# dsh-policy-ledger 截图与动图分镜脚本（Screenshot Storyboard）

本文档用于规范 `dsh-policy-ledger` 在 DSH Desktop 市场与多语言 README 中的视觉素材补拍标准（既有 `docs/assets/` 素材全部保留）。

## 既有素材盘点（保留）

- `docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png`：DSH Web UI 真实工具结果卡片截图。
- `docs/assets/dsh-policy-ledger-flow-v5-light.svg`：能力账与安装日志账双账结构图。
- `docs/assets/quickstart.png`：`node samples/quickstart/run.mjs` 真实运行输出截图。
- `docs/assets/dsh-policy-ledger-demo.gif`：核心操作动图。
- `docs/social-preview.png`：仓库分享卡片图。

## 补拍 / 更新分镜（1440×900，浅色主题，全量脱敏）

| 镜头 | 目标文件（建议） | 画面内容 | 脱敏与验收要点 |
| :--- | :--- | :--- | :--- |
| 镜头 1：能力快照与 R0–R3 工具卡片 | `docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png`（已就绪） | DSH 对话中调用自带样例返回声明能力、R0–R3 风险与阶段归因 | 仅使用 `samples/quickstart/input`，无真实路径与令牌 |
| 镜头 2：脱敏证据包导出与路径边界 | `docs/assets/dsh-policy-ledger-bundle-redaction.png` | 展示 `install_bundle` 输出 `<redacted>` 脱敏结果与 `manifest.json` SHA-256 摘要 | 确认所有 `token` / `secret` 均显示 `<redacted>` |
| 镜头 3：双账工作原理图 | `docs/assets/dsh-policy-ledger-flow-v5-light.svg`（已就绪） | 内存解析 `.tgz` → `snapshots` / `incidents` → 对账与 ZIP 导出 | 浅色底高对比、无文字截断 |
