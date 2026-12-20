# Status and Development（現況と開発）

Server MVP の現況と、開発に参加するときの入口です。状態の正本は [Server MVP 現況と引継ぎ](https://github.com/zawa356/RomRaiderServer/blob/main/docs/server_mvp_status.md)、進行管理の正本は [#74](https://github.com/zawa356/RomRaiderServer/issues/74) と各 Issue／PR です。このページは 2026-12-20 時点の要約で、最新の状態はリンク先で確認してください。

## 状態の語

| 語 | 意味 |
| --- | --- |
| PASS | 対象の版で実行して成功 |
| PASS（オーナー確認） | オーナーが実環境で確認して PASS と判定。リポジトリの証跡文書への取り込みは別途 |
| NOT RUN | 未実行 |
| BLOCKED | 人の操作・承認待ちなど外部要因で実行できない |
| 省略 | オーナー判断で実施しない。PASS としては数えない |

## 区分ごとの現況

| 区分 | 現況 |
| --- | --- |
| 自動受入（合成データ、PostgreSQL 16、CI の使い捨て Compose） | PASS |
| 本番VPS の起動、DB ロール・migration 検査 | PASS |
| HTTPS 入口の公開ゲート（合成データ限定） | PASS（[#118](https://github.com/zawa356/RomRaiderServer/pull/118)） |
| ChatGPT：Entra 認証、付与車両の取得、他車両の拒否（D1） | PASS（オーナー確認） |
| ChatGPT：planner なしでの計画下書き拒否（D6） | PASS（オーナー確認） |
| product-mcp 再起動後の継続（D5） | PASS（オーナー確認） |
| トークン更新後の継続（D4） | オーナーが 2026-12-20 19:03 JST 以降に再サインインなしでの成功を確認。サーバーログによる確認と証跡の取り込みは [#118](https://github.com/zawa356/RomRaiderServer/pull/118) が担当（2026-12-20 時点で未マージ） |
| Claude での合成データ取得 | PASS（オーナー確認） |
| 割り当てのない別アカウントの拒否（D2） | 省略（オーナー判断） |
| 無効化の即時反映（D3） | 本番では未実施。自動試験で代替（オーナー判断） |
| ChatGPT Live（音声） | NOT RUN |
| 日次バックアップ・監視タイマーの本番稼働 | 未確認 |
| Android 実機と本番 Server の結合 | NOT RUN（Android 側の Lab 検証は実施済み） |
| 実車 ECU・実 GNSS・実データ | NOT RUN（対象外） |

本番 DB に入っているのは合成データだけです。

## 機能と主な PR

| 機能 | 主な PR |
| --- | --- |
| 受信 API（端末 Bearer、原子的 ACK、重複排除、再送） | #5〜#17、#24 |
| GNSS／IMU 任意観測 | [#78](https://github.com/zawa356/RomRaiderServer/pull/78) |
| 参照層、計測計画、MCP の統合 | [#88](https://github.com/zawa356/RomRaiderServer/pull/88) |
| 認証付き MCP | [#80](https://github.com/zawa356/RomRaiderServer/pull/80)、[#115](https://github.com/zawa356/RomRaiderServer/pull/115)、[#117](https://github.com/zawa356/RomRaiderServer/pull/117) |
| 端末ペアリング登録 | [#103](https://github.com/zawa356/RomRaiderServer/pull/103) |
| 本番 Compose、DB ロール分離、バックアップ・監視スクリプト | [#106](https://github.com/zawa356/RomRaiderServer/pull/106) |
| 入口（nginx、Cloudflare named tunnel） | [#114](https://github.com/zawa356/RomRaiderServer/pull/114) |
| 文書の最新化（Sprint 6） | [#120](https://github.com/zawa356/RomRaiderServer/pull/120) |

## 実データ・実機を投入する前の条件

| 条件 | Issue |
| --- | --- |
| 実 GNSS を MCP で扱う方針の決定 | [#91](https://github.com/zawa356/RomRaiderServer/issues/91) |
| 未来時刻の観測の扱い | [#109](https://github.com/zawa356/RomRaiderServer/issues/109) |
| ペアリングの本番有効化と入口対策、Android 実機結合 | [#111](https://github.com/zawa356/RomRaiderServer/issues/111)、[#101](https://github.com/zawa356/RomRaiderServer/issues/101) |
| Android 側の wire 差分 | [Android #36](https://github.com/zawa356/RomLogger_AndroidApp/issues/36) |
| 実データ移行 | 認証・保全の受入後にオーナーが別途承認 |

## 後続の改善候補

| Issue | 内容 |
| --- | --- |
| [#92](https://github.com/zawa356/RomRaiderServer/issues/92) | IMU 取付キャリブレーションと車両基準の G |
| [#93](https://github.com/zawa356/RomRaiderServer/issues/93) | センサー間の時刻整合 |
| [#94](https://github.com/zawa356/RomRaiderServer/issues/94) | 表示プリセットの配信契約 |
| [#95](https://github.com/zawa356/RomRaiderServer/issues/95) | 帰宅後解析の補助（区間、時間ビン集計、分位点） |
| [#6](https://github.com/zawa356/RomRaiderServer/issues/6) | `/health` の DB 到達確認、アプリ内 429・メトリクスなどの残件 |
| [#122](https://github.com/zawa356/RomRaiderServer/issues/122) | 設定例ファイルに `MCP_ALLOWED_REDIRECTS` の行がない |
| [#7](https://github.com/zawa356/RomRaiderServer/issues/7)、[#8](https://github.com/zawa356/RomRaiderServer/issues/8)、[#9](https://github.com/zawa356/RomRaiderServer/issues/9)、[#10](https://github.com/zawa356/RomRaiderServer/issues/10)、[#73](https://github.com/zawa356/RomRaiderServer/issues/73)、[#76](https://github.com/zawa356/RomRaiderServer/issues/76) | MVP 外の後続 |

## ロードマップ

Server 先行で MVP を進めています（M0〜M4）。定義と運用ルールは [Server MVP ロードマップ](https://github.com/zawa356/RomRaiderServer/blob/main/docs/server_mvp_roadmap.md)、マイルストーンと PR の対応は [現況 §5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/server_mvp_status.md) にあります。

## 開発に参加するとき

1. **最新 `main` から branch を切ります。** 過去の sprint branch を起点にしません。
2. [AGENTS.md](https://github.com/zawa356/RomRaiderServer/blob/main/AGENTS.md) の作業ルールを読みます（Server MVP 優先、1 Issue 1 PR、`main` へ直接 push しない、既存 migration を編集しない、実車・本番操作は開発 CI と分離）。
3. 作業は [開発指示書の一覧](https://github.com/zawa356/RomRaiderServer/blob/main/docs/instructions/README.md) で明示された指示書だけを実行します。
4. PR には関連 Issue、変更範囲、受入条件、試験結果（PASS／FAIL／NOT RUN）、対象 HEAD、残課題を書きます。
5. 合成データだけを使い、実ホスト名・ID・座標・秘密値をリポジトリや Wiki に置きません（公開リポジトリ）。

| 資料 | 用途 |
| --- | --- |
| [ドキュメント一覧](https://github.com/zawa356/RomRaiderServer/blob/main/docs/README.md) | 利用・運用／開発／IF／設計／履歴の索引 |
| [製品 v1 パッケージ](https://github.com/zawa356/RomRaiderServer/blob/main/product_v1/README.md)、[製品 MCP パッケージ](https://github.com/zawa356/RomRaiderServer/blob/main/product_mcp/README.md) | 実装メモ |
| [Server runbook](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/server_runbook.md) | ローカルでの起動と試験 |
| [総合受入の手順と受入表](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/acceptance_s4.md) | 合成データの総合受入 |
| [設計ベースライン（要件・基本設計など）](https://github.com/zawa356/RomRaiderServer/blob/main/docs/README.md#4-要件設計) | 長期目標。MVP の実装範囲より広い |

## このWikiの更新方針

- 正本はリポジトリ `main` の文書です。Wiki は概要と案内に限り、本文を転載しません。
- 状態が変わったら、まずリポジトリの [現況](https://github.com/zawa356/RomRaiderServer/blob/main/docs/server_mvp_status.md) を更新し、Wiki は要約とリンクだけを直します。
- 公開されるため、実ホスト名・IP・認証情報・テナント／アプリ／車両／端末／subject の識別子・位置・個人情報・スクリーンショットを載せません。
