# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**面向 DeepSeek Harness 的唯讀安裝健檢與信任帳本外掛——安裝前從本機 `.tgz` 純記憶體抽取宣告能力與 R0–R3 風險，逐項斷言快照一致性，並將安裝失敗日誌精準歸因至階段與修復動作。**

![dsh-policy-ledger 在 DeepSeek Harness Web UI 中的真實工具結果卡片](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0`（相容 `0.4.1-alpha.1` PTC 預設模式） · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · 記憶體解析 · 預設唯讀

### 裝完後第一句試試

> 幫我用內建範例做一次安裝健檢：這個套件有哪些能力、風險幾級、安裝失敗的那行日誌是什麼原因？

## 簡介

`dsh-policy-ledger` 在安裝第三方 DeepSeek Harness（DSH）外掛前提供唯讀健檢：純記憶體解析本機 npm `.tgz`（不解壓落盤、不執行套件內程式碼），抽取宣告的 tools、bundle/client/bin/skill、建置腳本、對外主機與憑證引用，並依固定規則折算為 R0–R3 風險等級。

安裝失敗時，`install_diagnose` 可將原始日誌歸因到 `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown` 階段，回傳錯誤碼、根因、三條可執行建議與信心度，並支援透過 `install_bundle` 產出脫敏後的事件證據 ZIP 檔。

## 快速上手

在 DeepSeek Harness Profile 中安裝外掛：

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

驗證註冊並執行隨套件附帶的合成範例：

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## 核心能力

- **純記憶體能力快照（`trust_capability_snapshot`）**：從 `.tgz` 抽取 `name`、`version`、`integrity`、`risk`、`caps`、`tool_names`、`outbound_hosts`、`cred_refs`、`build_scripts` 與 `unknowns`，不落盤且不執行套件程式碼。
- **確定性 R0–R3 風險評估（`trust_risk_report` / `trust_risk_matrix`）**：依固定權重折算 R0–R3，並輸出多套件車隊風險矩陣。
- **快照比對與 tarball 斷言（`trust_diff` / `trust_assert_tarball`）**：比對兩次快照的能力增減與風險升級，或重讀 `.tgz` 逐項斷言 `pass` / `missing` / `extra` / `changed`。
- **安裝日誌歸因與環境探針（`install_diagnose` / `install_probe`）**：定位失敗階段並給出修復建議；僅在顯式傳入 `network: true` 時執行 5 秒逾時 registry 連通性測試。
- **脫敏事件證據包（`install_bundle`，R1 本機寫入）**：自動遮蔽 `token` / `secret` / `password` / `api_key`，打包 `incident.json`、`log.redacted.txt` 與含 SHA-256 的 `manifest.json`。

## 工作原理

![dsh-policy-ledger 能力帳與安裝日誌帳結構圖](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **能力帳（Tarball Snapshot）**：於記憶體透過 `fflate` 解析 `.tgz`（8 MiB 輸入 / 32 MiB 解壓 / 5000 條目上限），寫入宿主 `trust` 儲存域 `snapshots` 表。
2. **日誌帳（Install Incidents）**：解析安裝日誌並寫入 `incidents` 表。
3. **對帳與證據匯出**：執行 `trust_diff` / `trust_assert_tarball` 對帳，或輸出脫敏 ZIP 證據包。

![dsh-policy-ledger quickstart 真實執行輸出](docs/assets/quickstart.png)

## 命令、工具與介面

外掛註冊 9 個代理工具（含 1 個相容別名）並提供 `dsh-policy-ledger` CLI：

| 工具名 | 風險等級 | 用途說明 |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | 純記憶體解析 `.tgz` 並產生能力快照與 R0–R3 風險 |
| `trust_diff` | R0 | 比對兩個快照的能力變更與風險升級 |
| `trust_assert_tarball` / `trust_assert` | R0 | 重讀 `.tgz` 與快照逐項斷言一致性 |
| `trust_risk_report` / `trust_risk_matrix` | R0 | 拆解單套件風險因子或產生車隊風險矩陣 |
| `install_diagnose` / `install_probe` | R0 | 安裝日誌階段歸因與環境／選用連通性探針 |
| `install_bundle` | R1 | 輸出脫敏事件證據 ZIP（`$DSH_TRUST_HOME/bundles/`） |

完整參數見 [docs/configuration.md](docs/configuration.md)。

## 配置

無 Schemastery 外掛設定鍵；執行期透過三個環境變數控制路徑邊界（詳見 [docs/configuration.md](docs/configuration.md)）：

- `DSH_TRUST_HOME`：證據包 `bundles/*.zip` 與探針寫入檢查根目錄（預設 `$DSH_HOME/storages/dsh-policy-ledger`）。
- `DSH_TRUST_INPUT_ROOTS`：允許讀取 `.tgz` 與日誌的輸入根目錄清單（越界報 `E_TRUST_PATH_NOT_ALLOWED`）。
- `DSH_HOME`：宿主儲存根目錄回退值。

## 安全邊界、權限與已知限制

- **不執行目標套件程式碼**：`.tgz` 全程在記憶體解析，不落盤解壓、不觸發 `postinstall`。
- **嚴格防壓縮炸彈上限**：單檔上限 `8 MiB`（`E_TRUST_ARCHIVE_LIMIT`）、解壓上限 `32 MiB`、tar 條目上限 `5000`（`E_TRUST_TARBALL_LIMIT`）。
- **宣告面折算非安全認證**：R0–R3 不替代人工程式碼審計，也不充當自動攔截門禁。

## 相容性

- **DeepSeek Harness**：`>=0.4.0-rc.1 <0.5.0-0`（相容 `0.4.1-alpha.1` PTC 預設模式）
- **Node.js**：`^24.22.3 || >=26.13.1`
- **執行期依賴**：`fflate`、`zod`

## 擴展與進階

- 在生產環境顯式設定 `DSH_TRUST_INPUT_ROOTS` 限定可掃描目錄。
- 常見安裝失敗排障見 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)。

## FAQ

**會自動攔截或修復失敗的外掛嗎？** 不會，本外掛僅提供唯讀診斷與信任帳本（僅 `install_bundle` 輸出脫敏證據包）。

**`install_probe` 預設會連網嗎？** 不會，僅顯式傳入 `network: true` 時才測試 registry 連通性。

**與舊版 `dsh-install-audit` / `dsh-install-ledger` 的關係？** 兩者已於 `2026-12-06` 棄用，新使用者統一改用 `dsh-policy-ledger`。

## 生態與互操作

`dsh-policy-ledger` 屬於 PerryLink DeepSeek Harness 外掛家族，完整目錄見 [docs/family.md](docs/family.md)。

## 開發與授權

```bash
pnpm install --frozen-lockfile
pnpm run check
```

授權條款：[Apache-2.0](LICENSE)。
