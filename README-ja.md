# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**DeepSeek Harness 向けの読み取り専用インストール診断・信頼台帳プラグイン。ローカル `.tgz` をメモリ上で解析して宣言能力と R0–R3 リスクを抽出し、スナップショット整合性検証と失敗ログの原因特定を行います。**

![DeepSeek Harness Web UI 上の dsh-policy-ledger ツール結果カード](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0`（`0.4.1-alpha.1` PTC デフォルト対応） · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · メモリ内解析 · デフォルト読み取り専用

### インストール後の最初のプロンプト例

> 同梱サンプルでインストール診断を実行してください：このパッケージの能力、リスク等級、失敗ログ行の原因は何ですか？

## 概要

`dsh-policy-ledger` はサードパーティ製 DeepSeek Harness（DSH）プラグインを導入する前に読み取り専用の事前検査を行います。ローカル npm `.tgz` を展開・実行せずメモリ上で解析し、宣言された tools、bundle/client/bin/skill、ビルドスクリプト、外部接続先、認証情報参照を抽出して R0–R3 リスクへ分類します。

インストール失敗時は `install_diagnose` がログを `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown` の各段階に帰属させ、エラーコード・根本原因・3 つの修復手順・信頼度を返します。`install_bundle` で秘匿化済み ZIP 証拠パッケージも出力できます。

## クイックスタート

DeepSeek Harness プロファイルへインストールします：

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

登録確認と付属サンプルの実行：

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## 主な機能

- **メモリ内能力スナップショット（`trust_capability_snapshot`）**：ディスク展開・コード実行なしで `.tgz` から宣言面と R0–R3 リスクを抽出。
- **決定的 R0–R3 リスク評価（`trust_risk_report` / `trust_risk_matrix`）**：固定重みで R0–R3 を算出し、複数パッケージのリスクマトリクスを生成。
- **スナップショット差分と tarball 検証（`trust_diff` / `trust_assert_tarball`）**：差分比較や `.tgz` 再読込による `pass` / `missing` / `extra` / `changed` 検証。
- **インストールログ診断と環境プローブ（`install_diagnose` / `install_probe`）**：失敗段階の特定と環境検査（`network: true` 指定時のみ 5 秒タイムアウトで registry 疎通確認）。
- **秘匿化済み証拠 ZIP（`install_bundle`、R1 ローカル書込）**：`token` / `secret` / `password` / `api_key` を `<redacted>` に置換して ZIP 化。

## 動作原理

![dsh-policy-ledger 能力台帳とログ台帳の構造図](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **能力台帳**：`fflate` によりメモリ内で `.tgz` を解析（入力 8 MiB / 展開 32 MiB / 5000 エントリ上限）し、`trust` ストレージの `snapshots` テーブルへ保存。
2. **ログ台帳**：失敗ログを解析し `incidents` テーブルへ記録。
3. **突合と証拠出力**：`trust_diff` / `trust_assert_tarball` で検証し、必要に応じて秘匿化 ZIP を生成。

![dsh-policy-ledger quickstart の実行結果](docs/assets/quickstart.png)

## コマンド、ツールとインターフェース

9 つのエージェントツールと `dsh-policy-ledger` CLI を提供します：

| ツール名 | リスク | 説明 |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | `.tgz` をメモリ解析して能力スナップショットと R0–R3 リスクを生成 |
| `trust_diff` | R0 | 2 つのスナップショット間の能力差分とリスク上昇を比較 |
| `trust_assert_tarball` / `trust_assert` | R0 | `.tgz` を再読込してスナップショットとの整合性を検証 |
| `trust_risk_report` / `trust_risk_matrix` | R0 | 単体リスク内訳または複数パッケージのリスクマトリクスを出力 |
| `install_diagnose` / `install_probe` | R0 | インストールログの段階診断と環境／任意疎通プローブ |
| `install_bundle` | R1 | 秘匿化済み証拠 ZIP を書き出し（`$DSH_TRUST_HOME/bundles/`） |

詳細は [docs/configuration.md](docs/configuration.md) を参照してください。

## 設定

Schemastery 設定キーはなく、実行時は 3 つの環境変数でパス境界を制御します（[docs/configuration.md](docs/configuration.md)）：

- `DSH_TRUST_HOME`：証拠 ZIP（`bundles/*.zip`）と書き込み検査のルート（既定 `$DSH_HOME/storages/dsh-policy-ledger`）。
- `DSH_TRUST_INPUT_ROOTS`：`.tgz` およびログ読み取りを許可するルート一覧（範囲外は `E_TRUST_PATH_NOT_ALLOWED`）。
- `DSH_HOME`：ホストストレージルートのフォールバック。

## セキュリティ境界、権限と既知の制限

- **対象パッケージコードを実行しない**：展開せず、`postinstall` 等のスクリプトも実行しません。
- **厳格なアーカイブ上限**：単一 `.tgz` `8 MiB`（`E_TRUST_ARCHIVE_LIMIT`）、展開 `32 MiB`、tar エントリ `5000`（`E_TRUST_TARBALL_LIMIT`）。
- **静的宣言の分類であり監査の代替ではない**：R0–R3 は自動遮断ゲートや認証ではありません。

## 互換性

- **DeepSeek Harness**：`>=0.4.0-rc.1 <0.5.0-0`（`0.4.1-alpha.1` PTC デフォルト対応）
- **Node.js**：`^24.22.3 || >=26.13.1`
- **ランタイム依存**：`fflate`、`zod`

## 拡張と応用

- 本番環境では `DSH_TRUST_INPUT_ROOTS` を明示設定して読み取り範囲を制限できます。
- よくある障害対処は [TROUBLESHOOTING.md](TROUBLESHOOTING.md) を参照してください。

## FAQ

**失敗したプラグインを自動で遮断・修復しますか？** いいえ。読み取り専用の診断と台帳機能に専念します（ローカル書込は `install_bundle` のみ）。

**`install_probe` は既定で通信しますか？** いいえ。`network: true` を明示したときのみ 5 秒タイムアウトで疎通確認します。

**旧 `dsh-install-audit` / `dsh-install-ledger` との関係は？** `2026-12-06` に非推奨となり、`dsh-policy-ledger` に統合されました。

## エコシステムと相互運用

`dsh-policy-ledger` は PerryLink DSH プラグイン群の一員です。全一覧は [docs/family.md](docs/family.md) をご覧ください。

## 開発とライセンス

```bash
pnpm install --frozen-lockfile
pnpm run check
```

ライセンス：[Apache-2.0](LICENSE)。
