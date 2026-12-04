# 構成

[← 設計書の目次へ](../design.md)

## システム構成

**Workers + Static Assets で 1 つの Worker にまとめる。** 静的ファイルと `/api/*` が同じオリジンになる。

```
[Browser] ──> Cloudflare Workers（1 つの Worker）
                ├─ Static Assets          … web/ の HTML/CSS/JS を配信
                └─ /api/* (Hono)
                     ├─ D1 (SQLite)            … ユーザー・自己ベスト・生ログ・統計
                     ├─ Rate Limiting binding  … 回転の頻度制限
                     ├─ Turnstile 検証          … ユーザー作成時のボット判定
                     ├─ Cache API              … ランキング上位（120 秒）・統計（10 分）のキャッシュ
                     └─ Cron Trigger（1 時間ごと） … 統計の集計、古い user_creations の削除
```

- `wrangler` の `assets` で `web/` を配信し、`run_worker_first: ["/api/*"]` で API だけ Worker のコードを通す。静的ファイルの配信は Workers のリクエスト数に数えない
- 同じオリジンなので CORS のプリフライトが不要で、`*.workers.dev` でも独自ドメインでも同じ形で動く

### 採らなかった案

- **Pages + 別の Worker**（v0.2 まで）: `*.pages.dev` と `*.workers.dev` でオリジンが分かれ、`Authorization` ヘッダーのせいで毎回 CORS のプリフライトが走る。`/api` を同じオリジンに流すには独自ドメインでのルート設定が要る
- **Pages Functions**: 同じオリジンにはなるが、今の Cloudflare は新規なら Workers + Static Assets を勧めている。使いたいバインディング（Rate Limiting など）の対応も確認が要る

## 技術選定

| 項目 | 採用 | 理由 |
|------|------|------|
| フロント | 素の HTML/CSS/JS（後で必要なら Vite） | 画面が 3 つ（プレイ・ランキング・統計）だけで、フレームワーク不要 |
| グラフ | SVG を手で描く（ライブラリなし） | 外部スクリプトを読まないので CSP（`script-src 'self'` と Turnstile のみ）を変えずに済む |
| API | Workers + Hono | ルーティングとミドルウェアが軽い |
| 配信 | Workers Static Assets | API と同じオリジンにできる |
| DB | D1 | 無料枠あり、SQL が使える |
| 開発 | wrangler（ローカルで D1 も動く） | |

## ディレクトリ構成（案）

```
hamari-challenge/
├─ docs/
│  ├─ design.md          ← 設計書の入口（目次・決定事項・未決事項）
│  └─ design/            ← テーマごとの詳細
├─ web/                  ← Static Assets（静的ファイル）
│  ├─ _headers           ← CSP などのレスポンスヘッダー（HTML は Worker のコードを通らないため）
│  ├─ index.html
│  ├─ ranking.html
│  ├─ stats.html
│  └─ app.js
├─ src/                  ← Worker
│  ├─ index.ts           ← Hono ルーティング、Cron のハンドラ
│  ├─ lottery.ts         ← 抽選
│  ├─ stats.ts           ← 統計の集計（Cron）と区間の計算
│  ├─ auth.ts
│  ├─ db.ts
│  └─ denominators.ts    ← 分母の一覧（API の許可リストと画面のタブで共有）
├─ migrations/
│  └─ 0001_init.sql
├─ wrangler.jsonc
└─ README.md
```
