# Getting Started（始め方）

立場ごとの最初の手順と、読むべき正本をまとめます。コマンドの詳細や注意点は各リンク先を正としてください。

## AI から使う利用者（ChatGPT／Claude）

前提：サーバー管理者が本番環境と Entra ID のアプリ登録を済ませ、あなたのアカウントがそのアプリに割り当てられていること。

1. ChatGPT（Web）または Claude の設定から、カスタムコネクタ（MCP サーバー）を追加します。URL は管理者から伝えられた `https://<MCPホスト>/mcp`、認証は OAuth、クライアント ID とシークレットは空欄です。
2. 接続すると、サーバーの同意画面と Microsoft のサインイン画面が出るので、本人のアカウントで承認します。
3. チャットで「get_my_access を呼んで」と依頼し、表示された `subject` を管理者に伝えます（この時点では `granted: false` で、他のツールは使えません）。
4. 管理者が reader 役割と車両を付与すると、次の呼び出しから使えます。使い方は [[MCP-and-AI]] を参照してください。

注意：

- ChatGPT のカスタムコネクタはプランや画面の版によって表示場所が異なります。Claude を使う場合は、サーバー側で Claude の callback を許可しておく必要があります（管理者の作業）。
- Claude Code（ローカルのループバック redirect）は本番構成では接続できません。対象は claude.ai（Web・Desktop・モバイル）です。

正本：[Entra／ChatGPT／Claude 接続手順](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md)（C：ChatGPT、C2：Claude、D：付与と確認、F.5：よくある失敗）

## サーバー管理者（初回構築）

前提：Ubuntu 24.04、Docker Engine と Compose v2、リポジトリを固定 SHA で配置した VPS。公開・トンネル作成・DNS 変更はオーナーの承認後に行います。

| 順序 | 作業 | 正本 |
| --- | --- | --- |
| 1 | `.env.production` を作成（初回のみ `cp -n`、`chmod 600`）し、`CHANGE_ME` を端末上で置換 | [本番運用の最小準備 §2・§3](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md) |
| 2 | `compose.production.yaml` で起動し、ヘルス・DB ロール・migration を確認 | 同 §2 |
| 3 | Entra ID のアプリ登録、スコープ、管理者同意 | [接続手順 A](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) |
| 4 | 入口（nginx＋Cloudflare named tunnel）の構築と実経路ゲートの判定 | [入口 README](https://github.com/zawa356/RomRaiderServer/blob/main/deploy/ingress/README.md) |
| 5 | 公開前チェックリストの確認 | [本番運用の最小準備 §5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md) |
| 6 | 利用者への付与（`mcp-admin`） | [接続手順 D・F.4](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) |
| 7 | 日次バックアップと監視タイマーの設定 | [本番運用の最小準備 §7・§9](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md) |

起動の最小例（値はすべて例示）：

```bash
cp -n .env.production.example .env.production && chmod 600 .env.production   # CHANGE_ME を端末で置換
P="docker compose -f compose.production.yaml --env-file .env.production"
$P config -q          # 検証のみ（config の内容は表示しない。秘密が展開されるため）
$P up -d --build
$P --profile ops build
$P --profile ops run --rm ops python -m product_v1.db_roles check
```

- 旧PoC の `compose.yaml` と重ねて起動しないでください。
- `.env.production` を変更したら `restart` ではなく `up -d` でコンテナを作り直します。
- `down -v` は DB 本体を消すため、本番では実行しません。

日常運用（更新、バックアップ、トラブル対応）は [[Operations]] を参照してください。

## 端末を登録する管理者

端末の初回登録は、管理者が発行する短期・単回の 8 桁ペアリングコードで行います。**既定では無効**で、有効化には秘密鍵（`ROMLOGGER_ENROLLMENT_SECRET`）と信頼するプロキシの設定が必要です。

1. 車両を CLI で作成し、`vehicle_id` を控えます。
2. `product_v1.enrollment issue` でコードを発行します（既定 5 分有効、1 回だけ表示）。
3. コードを口頭または画面で利用者に伝え、Android の初回登録画面にサーバー URL と一緒に入力してもらいます。
4. 失敗時は `status` で状態を確認し、必要なら再発行します。

本番では管理 CLI を `--profile ops run --rm ops …` で実行します。コード・トークン・実 URL を Issue やチャットに貼らないでください。

正本：[ペアリング登録 runbook](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/device_enrollment.md)、[端末ペアリング登録 契約 v1](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/device_enrollment_v1.md)

> Android 実機との本番結合は未検証です（[#101](https://github.com/zawa356/RomRaiderServer/issues/101)）。本番でペアリングを有効化する前に [#111](https://github.com/zawa356/RomRaiderServer/issues/111) の確認事項を見てください。

## 開発者

1. 最新 `main` から branch を切ります。過去の sprint branch を起点にしません。
2. [AGENTS.md](https://github.com/zawa356/RomRaiderServer/blob/main/AGENTS.md) と [開発指示書の一覧](https://github.com/zawa356/RomRaiderServer/blob/main/docs/instructions/README.md) を読みます。明示された指示書だけを実行します。
3. ローカル環境は [Server runbook](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/server_runbook.md)（ループバックのみの開発用 Compose）を使います。
4. 合成データの総合受入は [総合受入の手順と受入表](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/acceptance_s4.md) にあります。

API と契約：

| 対象 | 正本 |
| --- | --- |
| 受信 API | [通信契約 v1](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/server_agent_wire_v1.md)、[OpenAPI](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/agent_api_v1.openapi.json) |
| 参照層・MCP | [S2〜S4 共有契約](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/server_s2_s4_shared_contracts.md)、[製品MCP運用ガイド §6](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp.md) |
| 計測計画 | [計測計画 v1](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/measurement_plan_v1.md) |

詳しくは [[Status-and-Development]] を参照してください。
