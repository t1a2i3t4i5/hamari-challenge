# 統計

[← 設計書の目次へ](../design.md)

みんなが回した結果をすべて残し、理論どおりの分布が実測で積み上がっていく様子を公開する。作り手にとって一番嬉しいところなので、**生ログは第 1 段階（最初の週末）から貯める**（[実装の段階](../design.md#実装の段階)）。

## 全体の流れ

```
POST /api/spin ──> spin_logs に 1 行追加（毎回）
                   users の累計回転数・回数を加算（毎回）
                         │
      Cron（1 時間ごと） ─┘ 増えた行だけを読む
                         ▼
                   stats_histogram（分母 × 区間 → 件数）
                   stats_daily（分母 × 日 → 回数・回転数・最大ハマり）
                         │
GET /api/stats ──────────┘（Cache API で 10 分キャッシュ）
```

- 公開する数字は最大 1 時間遅れる
- 統計の側には不正対策が要らない。抽選はサーバで行うので、誰がどれだけ回しても正しい乱数のサンプルになる（ボットの回転も含めて統計に入れてよい）

## 生ログ（`spin_logs`）

- 1 回の「回す」ごとに 1 行。残すのは**分母・回転数・日時だけ**で、誰が回したか・IP・国などは残さない（個人をたどれないようにする）
- テーブル定義は [データモデル](data-model.md#テーブル定義)
- インデックスは張らない（`INTEGER PRIMARY KEY` の rowid だけ）。書き込みは 1 回あたり 1 行で済む
- 集計は rowid の範囲で読むので、インデックスがなくても増えた分だけを読める
- 消さずに残し続ける。D1 Free の容量上限（1 データベース 500 MB）に近づいたら扱いを決める（未決事項）
  - 1 行は 30 バイト前後の見込みで、上限まで約 1,500 万行（要計測）。無料枠の上限ペース（1 日約 3 万回転）で回され続けても 1 年以上もつ

## 1 時間ごとの集計

Cron Trigger（1 時間ごと。`user_creations` の削除と同じ Cron）で行う。

1. `stats_meta` から前回までに集計した最後の id（`last_log_id`）を読む
2. 今回の範囲の終わりを `MIN(MAX(id), last_log_id + 50,000)` にする（1 回の処理量に上限を設け、CPU 時間を抑える。残りは次回）
3. 次の 3 つを `db.batch()` で **1 トランザクション**として実行する。途中で失敗しても二重に数えたり取りこぼしたりしない
   1. 範囲内の行を `(denominator, bin)` で `GROUP BY` し、`stats_histogram` に件数を足し込む
   2. 範囲内の行を `(denominator, 日付)` で `GROUP BY` し、`stats_daily` に回数・回転数を足し込み、最大ハマりを更新する
   3. `stats_meta.last_log_id` を範囲の終わりに更新する

```sql
-- 3-1（区間の計算式は下の「区間の切り方」。分母ごとの w と B はコードの定数から埋め込む）
INSERT INTO stats_histogram (denominator, bin, count)
SELECT denominator, <区間の式>, COUNT(*)
FROM spin_logs
WHERE id > ?1 AND id <= ?2
GROUP BY 1, 2
ON CONFLICT (denominator, bin) DO UPDATE SET count = count + excluded.count;

-- 3-2（日付は日本時間）
INSERT INTO stats_daily (denominator, day, plays, spins, max_hamari)
SELECT denominator, date(created_at / 1000, 'unixepoch', '+9 hours'), COUNT(*), SUM(hamari), MAX(hamari)
FROM spin_logs
WHERE id > ?1 AND id <= ?2
GROUP BY 1, 2
ON CONFLICT (denominator, day) DO UPDATE SET
  plays = plays + excluded.plays,
  spins = spins + excluded.spins,
  max_hamari = MAX(max_hamari, excluded.max_hamari);

-- 3-3
UPDATE stats_meta SET value = ?2 WHERE key = 'last_log_id';
```

- SQLite の仕様で、`INSERT ... SELECT ... ON CONFLICT` は構文があいまいになる場合があるので、`SELECT` に `WHERE` を付けておく（上の例は `WHERE id > ...` があるので問題ない）
- 第 2 段階で集計を入れたとき、`last_log_id = 0` から始めれば第 1 段階で貯めた生ログもそのまま集計される

### 区間の切り方（ヒストグラム）

回転数そのものごとに数えると、集計表の行が多くなり書き込みが増える。分母ごとに区間を切る。

- 区間の幅 `w = max(1, round(d / 10))`
- 区間の数の上限 `B = ceil(10d / w)`。10d 回転を超えたものは最後の区間「それ以上」にまとめる
- 区間の番号 `bin = min(floor((hamari - 1) / w), B)`。区間 `bin` は `bin·w + 1` 〜 `(bin + 1)·w` 回転

| 分母 | 幅 `w` | 区間の数 | 「それ以上」になる確率 |
|------|--------|----------|------------------------|
| 2 | 1 | 20 + 1 | 約 0.0001% |
| 99 | 10 | 99 + 1 | 約 0.004% |
| 319 | 32 | 100 + 1 | 約 0.004% |
| 399 | 40 | 100 + 1 | 約 0.004% |

## 統計ページで見せるもの

分母ごとに表示する。

| 項目 | 出どころ |
|------|----------|
| 理論値と実測の比較（分布のグラフ） | `stats_histogram`。理論値は区間ごとに `回数 × ((1-p)^(bin·w) - (1-p)^((bin+1)·w))`（最後の区間は `回数 × (1-p)^(B·w)`）。クライアントで計算する |
| 平均ハマり（理論値 `d` と実測） | `stats_daily` の `SUM(spins) / SUM(plays)` |
| みんなの累計（回数・回転数） | `stats_daily` の合計 |
| 日ごとの推移 | `stats_daily` |
| 史上最大ハマり | ランキングの 1 位（[データモデル](data-model.md#ランキング上位)のキャッシュ） |
| 今日の最大ハマり | `stats_daily` の今日の行 |
| 参加した人数（延べ） | `SELECT MAX(id) FROM users`（rowid の最大値なので 1 行で済む） |

## 貢献の表示

自分の回転が統計に積み上がっていることを見せて、回すこと自体に意味を持たせる（第 1 段階から入れる）。

- `users` に累計回転数（`total_spins`）と累計回数（`total_plays`）を持ち、`POST /api/spin` のたびに加算する（[データモデル](data-model.md#テーブル定義)）
  - 生ログには誰が回したかを残さないので、ユーザーごとの累計は別に持つ
- 表示（プレイ画面）
  - 第 1 段階: 「あなたは累計 12,345 回転ぶん、データに貢献しました」
  - 第 2 段階: 「全体の 0.3%」も添える（全体の累計は `GET /api/stats` の値なので最大 1 時間遅れる）
