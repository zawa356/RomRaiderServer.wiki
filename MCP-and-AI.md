# MCP and AI（AI からの利用）

ChatGPT や Claude から RomLogger のデータを参照する方法と、結果を読むときの注意をまとめます。接続の手順は [[Getting-Started]]、正本は [製品MCP運用ガイド](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp.md) と [Entra／ChatGPT／Claude 接続手順](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) です。

## 接続と権限の考え方

| 項目 | 内容 |
| --- | --- |
| 対応クライアント | ChatGPT（Web のカスタムコネクタ）、claude.ai（Web・Desktop・モバイルのカスタムコネクタ） |
| 本人確認 | Microsoft Entra ID（単一テナント）。サーバーが OAuth プロキシとして仲介します |
| 役割 | **reader**：参照（一覧・最新値・時系列・統計）。**planner**：reader に加えて計測計画の下書き保存 |
| 車両スコープ | 管理者が車両を 1 台ずつ付与します。付与されていない車両は「存在しない」と同じ `not_found` になります |
| 付与・停止 | サーバー管理者が管理 CLI で行い、次の呼び出しから即時に反映されます |

承認・配送の権限は MCP にはありません。AI が実車の設定を変えることはできません。

## ツール一覧

| ツール | 必要な役割 | 用途 |
| --- | --- | --- |
| `get_my_access` | 不要（認証のみ） | 自分の subject・役割・車両数を確認 |
| `list_vehicles` | reader | 参照できる車両の一覧 |
| `get_vehicle_status` | reader | 車両の最新値と直近の短期統計 |
| `list_parameters` | reader | 記録されている計測項目と単位 |
| `list_measurement_runs` | reader | 計測 run（記録のまとまり）の一覧 |
| `query_telemetry` | reader | 時系列データの取得（ページング付き） |
| `get_telemetry_stats` | reader | 期間・run ごとの件数・最小・最大・平均 |
| `list_plannable_parameters`、`get_plan_status` | reader | 計画に使える項目と、計画の状態 |
| `submit_plan_draft` | planner | 計測計画の**下書き保存のみ** |

## 自然言語での使い方の例

以下は合成データの車両を付与された場合の依頼例です。AI が適切なツールを選んで呼び出します。合成データは既定で除外されるため、合成データを見るときは「合成データも含めて」と伝えます（`include_synthetic=true`）。

| やりたいこと | 依頼の例 | 主に使われるツール |
| --- | --- | --- |
| 権限の確認 | 「get_my_access を呼んで、自分の権限を教えて」 | `get_my_access` |
| 車両と項目の把握 | 「見られる車両と、記録されている項目を単位付きで一覧にして」 | `list_vehicles`、`list_parameters` |
| 最新値 | 「合成データも含めて、テスト車両のエンジン回転数と水温の最新値を、取得時刻と鮮度も添えて教えて」 | `get_vehicle_status` |
| 時系列 | 「直近の計測 run で、エンジン回転数とスロットル開度の推移を時系列で見せて」 | `list_measurement_runs`、`query_telemetry` |
| 集計 | 「その run のエンジン回転数の最小・最大・平均と件数を出して」 | `get_telemetry_stats` |
| センサー別 | 「同じ run の GNSS と IMU の観測件数を比べて」 | `get_telemetry_stats` |
| 計画の下書き | 「計画に使える項目を確認して、次の計測で車速を追加する計画の下書きを作って。適用はしないで」 | `list_plannable_parameters`、`submit_plan_draft` |

最新値の応答は、たとえば次のような情報を含みます（値はすべて例示）。

```json
{
  "latest": {
    "P8": {
      "value": 1800.0, "unit": "rpm",
      "captured_at": "2026-01-01T00:00:10Z", "received_at": "2026-01-01T00:00:11Z",
      "stale": true, "synthetic": true, "missing_reason": null
    }
  }
}
```

## 結果を読むときの注意

- **鮮度**：`stale: true` は、指定した時間（既定 10 秒）より古い値という意味です。走行中のリアルタイム値とは限りません。
- **欠測**：測っていない値は `null` と `missing_reason` で返り、補完しません。AI に推定で埋めさせないでください。
- **別観測**：項目ごとの最新値は別々の観測から来ている場合があります（`record_id` で区別）。同時刻に測ったものとは限りません。
- **合成**：`synthetic: true` は試験用の合成データです。現時点で本番 DB に入っているのは合成データだけです。
- **単位**：統計は単位ごとに分けて集計し、異なる単位を混ぜません。
- **上限**：1 回の取得は時間範囲最大 7 日、項目 50 個、5,000 行、応答 1 MiB までです。超える場合は `next_cursor` で続きを取得します。
- **未実装**：条件式による抽出（where）と、既知サンプルの前後をまとめて取る検索（anchor）は未実装で、`unsupported` が返ります。

## 制約（MVP 時点）

| 項目 | 現状 |
| --- | --- |
| 実位置情報 | 実 GNSS を MCP で扱う方針は未決定です（[#91](https://github.com/zawa356/RomRaiderServer/issues/91)）。実位置データを付与する前に決める必要があります |
| IMU | 端末座標系・未校正のまま保存しています。車両基準の横 G などとしては使えません（[#92](https://github.com/zawa356/RomRaiderServer/issues/92)） |
| 未来時刻の観測 | 短期統計に未来時刻の観測が残る問題があります（[#109](https://github.com/zawa356/RomRaiderServer/issues/109)） |
| ChatGPT Live（音声） | 未検証です。運転中に画面操作を要求しない設計方針は維持しています |
| 実車への適用 | ありません。計画は下書きだけで、承認は管理者がサーバー上で行い、配送は模擬端末に限られます。本番では配送を無効に固定しています |
| 車両操作 | ECU 書き込み、DTC 消去などは実装しません |

## うまくいかないとき

| 症状 | 考えられる原因 |
| --- | --- |
| すべてのツールが `forbidden` | まだ付与されていない、または停止中。`get_my_access` の結果を管理者に伝えてください |
| 特定の車両が `not_found` | その車両が付与されていません |
| `submit_plan_draft` が出てこない／拒否される | planner 役割がありません（仕様） |
| 再サインインを求められる | サーバー側の鍵変更などで再認可が必要になった場合があります |

管理者向けの切り分け（Entra のエラーコードなど）は [接続手順 F.5](https://github.com/zawa356/RomRaiderServer/blob/main/docs/ops/product_mcp_entra_chatgpt_setup.md) を参照してください。
