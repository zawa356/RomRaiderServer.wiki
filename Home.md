# RomLogger Server Wiki

RomLogger は、車載クライアント（Android アプリ／Windows Agent）が読み取った ECU・GNSS・IMU の計測データをサーバーの PostgreSQL に保存し、ChatGPT や Claude などの AI から認証付き MCP で検索・集計・計測計画の下書きを行えるようにするシステムです。

> **このWikiは入口です。** 手順や仕様の正本はリポジトリ `main` の Markdown、API 契約、Issue／PR です。Wiki には概要と案内だけを置き、本文の全文転載はしません。食い違いがあればリポジトリ側を正としてください。

## 現在の状態（2026-12-20、Server MVP 区切り）

- 受信 API、参照層、計測計画（下書き・承認・模擬配送）、認証付き MCP、端末ペアリング、本番用 Compose は**実装済み**です。
- **合成データ**による自動受入（PostgreSQL 16、CI の使い捨て Compose）は PASS しています。
- 専用本番VPS で、合成データ限定の HTTPS 入口公開と ChatGPT／Claude の実接続を確認しています（詳細は [[Status-and-Development]]）。
- **実車・Android 実機・実データでの受入は未実施**です。ECU への書き込みや走行中の計測切替は実装していません。

## できること

| 機能 | 概要 |
| --- | --- |
| データ受信 | 端末ごとの Bearer 認証でバッチ受信。commit 後にだけ ACK を返し、重複排除と再送に対応 |
| 検索・集計（MCP） | 車両一覧、最新状態、項目一覧、計測 run 一覧、時系列、短期統計。値には単位・時刻・鮮度・合成フラグが付く |
| 計測計画 | AI は下書きの保存だけ。承認はサーバー管理者が CLI で行い、配送は模擬端末のみ |
| 端末登録 | 管理者が発行する短期・単回の 8 桁ペアリングコードで初回登録（既定は無効） |

## 3つのリポジトリ

| リポジトリ | 役割 |
| --- | --- |
| [RomRaiderServer](https://github.com/zawa356/RomRaiderServer)（このWiki） | 受信 API、PostgreSQL、製品 MCP、運用資料。製品文書の正本 |
| [RomLogger_AndroidApp](https://github.com/zawa356/RomLogger_AndroidApp) | Android 車載クライアント（ECU・GNSS・IMU の取得・送信・表示）。本番 Server との結合は未検証 |
| [RomRaider_agent](https://github.com/zawa356/RomRaider_agent) | Windows 版 RomRaider 連携 Agent（RRBridge）。Server MVP の間は追加開発を凍結 |

## 最初に読むページ

| あなたの立場 | 読むページ |
| --- | --- |
| 全体像を知りたい | [[Architecture]] |
| ChatGPT／Claude から使いたい | [[Getting-Started]] → [[MCP-and-AI]] |
| サーバーを構築・運用する | [[Getting-Started]] → [[Operations]] |
| 端末を登録する | [[Getting-Started]]（端末の登録） |
| 開発に参加する・状況を確認する | [[Status-and-Development]] |

## 主な正本へのリンク

- [README](https://github.com/zawa356/RomRaiderServer/blob/main/README.md)：製品の概要と構成
- [ドキュメント一覧](https://github.com/zawa356/RomRaiderServer/blob/main/docs/README.md)：利用・運用／開発／IF／設計／履歴
- [Server MVP 現況と引継ぎ](https://github.com/zawa356/RomRaiderServer/blob/main/docs/server_mvp_status.md)：PASS／FAIL／NOT RUN／BLOCKED と残課題

## 安全方針（要点）

- 計測は読み取りだけです。ECU 書き込み、ROM 読み書き、DTC 消去などの車両操作は実装しません。
- AI の提案を車両へ直接適用しません。計画は下書き保存のみで、承認は人がサーバー上で行います。
- 公開リポジトリのため、実ホスト名・ID・座標・秘密値は Wiki にもリポジトリにも置きません。本Wikiの値はすべて例示用です。
