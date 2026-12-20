# Architecture（構成）

現行の製品 v1 の構成を簡単に説明します。詳細と各コンポーネントの定義場所は [README の「構成」](https://github.com/zawa356/RomRaiderServer/blob/main/README.md#構成) が正本です。

## 全体図

```mermaid
flowchart LR
  subgraph Clients["車載クライアント（別リポジトリ）"]
    A["Android アプリ<br/>ECU・GNSS・IMU"]
    W["Windows Agent<br/>RRBridge（凍結中）"]
  end
  C["ChatGPT / Claude<br/>（カスタムコネクタ）"]
  CF["Cloudflare edge<br/>TLS 終端"] --> T["cloudflared<br/>（外向き接続のみ）"] --> N["nginx<br/>ホスト・パス限定"]
  A -- "HTTPS + 端末 Bearer" --> CF
  W -. "HTTPS + 端末 Bearer（未結合）" .-> CF
  C -- "HTTPS + OAuth" --> CF
  N -- "受信 API の経路" --> API["api-v1<br/>FastAPI"]
  N -- "MCP・OAuth の経路" --> MCP["product-mcp<br/>FastMCP"]
  MCP -- "上流 IdP" --> E["Microsoft Entra ID<br/>（単一テナント）"]
  API --> DB[("PostgreSQL 16")]
  MCP --> DB
```

## 2つの経路

### データの流れ（車載端末 → サーバー）

1. 車載端末が観測をバッチにまとめ、HTTPS で受信 API に送ります。認証は端末ごとの Bearer トークンです。
2. api-v1 はバッチを 1 トランザクションで保存し、commit が成功したときだけ ACK を返します。
3. ACK を受け取れなかった端末は同じ原本 ID で再送します。サーバーは重複を排除し、二重保存しません。
4. 実測（`device_sensor` など）と合成（`synthetic`）は区別して保存します。

正本：[Server–Agent 通信契約 v1](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/server_agent_wire_v1.md)、[Agent API v1 OpenAPI](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/agent_api_v1.openapi.json)

### AI からの参照（AI → MCP → 参照層）

1. ChatGPT／Claude はカスタムコネクタとして product-mcp に接続し、OAuth で認可を受けます。本人確認は Microsoft Entra ID（単一テナント）が行います。
2. product-mcp はサーバー側の付与表で、利用者ごとの役割（reader／planner）と参照できる車両を判定します。トークン内の自己申告は使いません。
3. 参照層が PostgreSQL から値を読み、単位・取得時刻・受信時刻・鮮度・合成フラグ付きで返します。

正本：[製品MCP運用ガイド](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp.md)、[製品参照層 v1](https://github.com/zawa356/RomRaiderServer/blob/main/docs/interfaces/read_model_v1.md)

## 入口（公開部分）

- 公開するのは Cloudflare 経由の HTTPS だけです。cloudflared は外向き接続のみで、VPS 側で受信ポートを開けません。
- nginx が API 用ホストと MCP 用ホストを分け、許可したパスだけを各サービスへ転送します。未知のホストや許可外のパスは拒否します。
- 未認証で呼べる MCP の `/register` には入口でレート制限をかけています。アクセスログはパスのみ（クエリ・ヘッダー・本文なし）です。
- DB、Docker、開発用ポートは公開しません。

正本：[入口 README](https://github.com/zawa356/RomRaiderServer/blob/main/deploy/ingress/README.md)、[本番運用の最小準備](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/production_readiness.md)

## データベースと権限

- PostgreSQL 16 を Alembic で管理しています（`python -m product_v1.migrate`）。
- DB 接続は 3 系統に分けています：**owner**（migration・管理 CLI・バックアップ）、**app**（受信 API）、**mcp**（product-mcp、参照と計画下書きのみ）。

## 旧PoC との区別

2026年10月の旧PoC（`app/`、`compose.yaml`、Caddy、静的 Bearer の `/mcp`、匿名の voice-demo、X270 模擬エージェント）はリポジトリに残っていますが、**製品の手順ではありません**。旧PoC の構成や手順を製品に適用しないでください。説明は [旧PoC README](https://github.com/zawa356/RomRaiderServer/blob/main/docs/legacy/poc_readme.md) にあります。

| 区分 | 製品 v1 | 旧PoC |
| --- | --- | --- |
| コード | `product_v1/`、`product_mcp/` | `app/` |
| Compose | `compose.production.yaml`（本番）、`deploy/ingress/`（入口） | `compose.yaml`、`compose.voice-demo.yaml` |
| MCP 認証 | OAuth（Entra）＋付与表 | 静的 Bearer／匿名 |
| 入口 | nginx＋Cloudflare named tunnel | Caddy |

## 長期設計との関係

設計ベースライン v1.0（2026-10）の要件・基本設計は、MVP の実装範囲より広い長期目標を含みます。実装済みかどうかは [[Status-and-Development]] と [Server MVP 現況](https://github.com/zawa356/RomRaiderServer/blob/main/docs/server_mvp_status.md) で確認してください。設計文書の一覧は [ドキュメント一覧 §4](https://github.com/zawa356/RomRaiderServer/blob/main/docs/README.md#4-要件設計) にあります。
