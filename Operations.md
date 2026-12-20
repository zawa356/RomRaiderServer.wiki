# Operations（運用）

本番サーバーの日常運用の入口です。手順の正本はリポジトリの運用文書で、このページは「どこを読めばよいか」の案内です。

> 本番の値（ホスト名、ID、パス、秘密）は Wiki・Issue・チャットに書かず、VPS の端末上だけで扱ってください。下記の値はすべて例示です。

## 正本の一覧

| 文書 | 内容 |
| --- | --- |
| [本番運用の最小準備](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md) | **本番の正本**。起動、環境変数の許可リスト、DB ロール分離、公開前チェック、バックアップと復元、ログ、監視 |
| [入口 README](https://github.com/zawa356/RomRaiderServer/blob/main/deploy/ingress/README.md) | nginx と Cloudflare named tunnel、`/register` のレート制限、実経路ゲートの判定 |
| [Server runbook](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/server_runbook.md) | ローカル・使い捨て環境の起動停止、migration、障害の切り分け、計画の承認と模擬配送 |
| [製品MCP運用ガイド](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp.md) | product-mcp の環境変数、付与、鍵のローテーション |
| [Entra／ChatGPT／Claude 接続手順](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) | Entra アプリ登録、client secret、付与と失効、よくある失敗 |
| [ペアリング登録 runbook](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/device_enrollment.md) | 端末登録コードの発行・失効・再登録 |

本番では、runbook や運用ガイドにある `exec api-v1 …`／`exec product-mcp …` の管理操作を、owner 接続の一回実行コンテナ（`--profile ops run --rm ops …`／`… mcp-admin …`）に読み替えます（[本番運用の最小準備 §2.1](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md)）。

## 共通の書き方

```bash
P="docker compose -f compose.production.yaml --env-file .env.production"
O="$P --profile ops run --rm"
```

## よく行う作業

| 作業 | 要点 | 正本 |
| --- | --- | --- |
| 状態確認 | `$P ps`、`/health`（api-v1）、`/healthz`（product-mcp、DB と付与表の到達も確認） | [本番運用 §2・§9](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md) |
| 更新 | `git` で固定 SHA に更新 → `$P up -d --build` → `$P --profile ops build` → `db_roles check`。`.env.production` はコピーし直さない | [README「始め方」](https://github.com/zawa356/RomRaiderServer/blob/main/README.md#始め方)、[本番運用 §2](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md) |
| 設定変更 | `.env.production` を直したら `up -d <サービス>` で作り直す（`restart` は設定を読み直さない） | [接続手順 F.5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) |
| 停止 | `$P stop`。**`down -v` は DB を消すので本番では実行しない** | [本番運用 §2](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md) |
| 利用者の付与・停止 | `$O mcp-admin grant-role …`／`grant-vehicle …`、即時停止は `disable`（`--actor` を必ず指定） | [接続手順 F.4](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) |
| 端末トークン | `product_v1.credentials status／revoke／rotate` | [ペアリング登録 runbook §3](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/device_enrollment.md) |
| client secret の更新 | 期限前に Entra で新しい「値」を作成 → `.env.production` 更新 → `up -d product-mcp` → 古い秘密を削除 | [接続手順 F.1・F.5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) |
| 計測計画の承認 | AI が保存した下書きを管理者が CLI で内容ハッシュを確認して承認。本番の配送は無効に固定 | [Server runbook §7](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/server_runbook.md) |

## バックアップと復元

- `scripts/ops/romlogger_backup.sh` を systemd タイマーで日次実行します。ダンプは **age で暗号化必須**で、暗号化の設定が無いと取得前に失敗します。既定で 7 世代を保持します。
- 復元は、復号をパイプの中だけで行い、平文ダンプをディスクに置きません。別の DB へ復元して確認してから切り替えます。
- VM の外への複製も運用側で用意します。

正本：[本番運用の最小準備 §7](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md)、[Server runbook §4・§5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/server_runbook.md)

> 本番での日次バックアップと監視タイマーの稼働、VM 外への複製は、2026-12-20 時点で証跡がなく**未確認**です（[現況 §6.1](https://github.com/zawa356/RomRaiderServer/blob/main/docs/server_mvp_status.md)）。

## 監視とログ

- `scripts/ops/romlogger_healthcheck.sh` を 5 分ごとに実行し、API・MCP・DB・コンテナ・ディスク使用率・バックアップの鮮度を確認します。異常時は `ALERT:` 行と exit 1 を返すので、既存の通知手段につなぎます。
- コンテナログは json-file で 10 MB×5 にローテーションします。入口のアクセスログはパスのみです。
- アプリは秘密・位置の値をログに出さない設計ですが、ログを共有する前にトークン・パスワード・座標が含まれていないか確認してください。

正本：[本番運用の最小準備 §8・§9](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md)

## 代表的なトラブル

| 症状 | 見る場所 |
| --- | --- |
| api-v1 が起動しない（`not migrated`、schema の版が合わない） | [Server runbook §6](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/server_runbook.md) |
| 端末が 401／403／409／503 を受ける | [Server runbook §6](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/server_runbook.md) |
| Entra のエラー（`AADSTS7000215`、`AADSTS50011`、`AADSTS65001`、`AADSTS50105`） | [接続手順 F.5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) |
| `/authorize` が 400（Claude 追加時など） | [接続手順 F.2・F.3](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md)。`MCP_ALLOWED_REDIRECTS` は既定を置き換えるため、ChatGPT の 2 種と Claude の callback を並べる（設定例ファイルに行が無い点は [#122](https://github.com/zawa356/RomRaiderServer/issues/122)） |
| 再起動後に再サインインを求められる | 署名鍵・暗号化鍵の変更、MCP ストアの volume 削除がないか（[接続手順 F.5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md)） |
| ペアリングで 403／429／503 | [ペアリング登録 runbook §4](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/device_enrollment.md) |
| 入口のゲートが「到達」と判定されるのに実際は使えない | Cloudflare の Challenge やエラーページで止まっていないか（[入口 README「実経路ゲートの判定」](https://github.com/zawa356/RomRaiderServer/blob/main/deploy/ingress/README.md)） |

## やってはいけないこと

- 旧PoC の `compose.yaml` と本番 Compose を重ねて起動する。
- DB や開発用ポート（API・MCP の内部ポート）を直接公開する、DNS を VPS の IP に直接向ける。
- `docker compose … config` の内容を表示・共有する（秘密が展開されます。検証は `config -q` を使う）。
- 秘密・トークン・ペアリングコードをチャット、Issue、PR、スクリーンショットに貼る。
- 手作業で migration の版を書き換える。
