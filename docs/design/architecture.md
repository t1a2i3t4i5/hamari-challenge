# 構成

[← 設計書の目次へ](../design.md)

## システム構成

```
[Browser] ── 静的ファイル ──> Cloudflare Pages
    │
    └─ fetch /api/* ───────> Cloudflare Workers (TypeScript)
                                 ├─ D1 (SQLite)            … ユーザー・自己ベスト
                                 ├─ Rate Limiting binding  … 回転の頻度制限
                                 └─ Turnstile 検証          … ユーザー作成時のボット判定
```

## 技術選定

| 項目 | 採用 | 理由 |
|------|------|------|
| フロント | 素の HTML/CSS/JS（後で必要なら Vite） | 画面が 2 つだけで、フレームワーク不要 |
| API | Workers + Hono | ルーティングとミドルウェアが軽い |
| DB | D1 | 無料枠あり、SQL が使える |
| 開発 | wrangler（ローカルで D1 も動く） | |

## ディレクトリ構成（案）

```
hamari-challenge/
├─ docs/
│  ├─ design.md          ← 設計書の入口（目次・決定事項・未決事項）
│  └─ design/            ← テーマごとの詳細
├─ web/                  ← Pages（静的ファイル）
│  ├─ index.html
│  ├─ ranking.html
│  └─ app.js
├─ api/                  ← Workers
│  ├─ src/
│  │  ├─ index.ts        ← Hono ルーティング
│  │  ├─ lottery.ts      ← 抽選
│  │  ├─ auth.ts
│  │  └─ db.ts
│  ├─ migrations/
│  │  └─ 0001_init.sql
│  └─ wrangler.toml
└─ README.md
```
