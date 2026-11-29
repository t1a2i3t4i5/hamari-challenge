# API

[← 設計書の目次へ](../design.md)

## 共通

- ベース: `/api`
- 認証: `Authorization: Bearer <token>`（`POST /api/users` と `GET /api/ranking` 以外は必須）
- エラー: `{ "error": { "code": "RATE_LIMITED", "message": "..." } }`

| エンドポイント | 認証 | 用途 |
|----------------|------|------|
| `POST /api/users` | 不要 | ユーザー作成（初回の「回す」で自動的に呼ぶ） |
| `POST /api/spin` | 必須 | 抽選 |
| `GET /api/ranking` | 任意 | ランキング |
| `GET /api/me` | 必須 | 自分の情報 |

## `POST /api/users` — ユーザー作成

初回の「回す」でクライアントが自動的に呼ぶ。ユーザーが入力するものはない（[ユーザー動線](user-flow.md)）。

リクエスト
```json
{ "turnstileToken": "..." }
```
レスポンス `201`
```json
{ "token": "base64url(32bytes)", "code": "K7Q2PX" }
```
処理
1. Turnstile を検証。失敗したら `403`
2. 同一 `ip_hash` の直近 1 時間の作成数が上限（仮: 5）なら `429`
3. 表示用 ID を採番（[データモデル](data-model.md#表示用-idcode)）
4. トークンを生成し、ハッシュだけ保存。本体はこのレスポンスでしか返さない

## `POST /api/spin` — 抽選

リクエスト
```json
{ "denominator": 319 }
```
レスポンス `200`
```json
{
  "denominator": 319,
  "hamari": 842,
  "probability": 0.0715,
  "isNewBest": true,
  "best": 842,
  "rank": 12
}
```
処理
1. トークン認証。無効なら `401`
2. 分母が許可リストにあるか確認、なければ `400`
3. レート制限（user_id と IP の両方）。超過したら `429`
4. 抽選（[抽選ロジック](lottery.md)）
5. 自己ベスト更新（[データモデル](data-model.md#自己ベスト更新1-クエリ)）
6. `stats` を加算
7. 更新があれば順位を計算して返す

## `GET /api/ranking?d=319` — ランキング

レスポンス `200`
```json
{
  "denominator": 319,
  "top": [
    { "rank": 1, "code": "K7Q2PX", "hamari": 2410, "probability": 0.00052, "achievedAt": 1764300000000 }
  ],
  "me": { "rank": 12, "code": "M4XW9R", "hamari": 842 },
  "totalSpins": 1234567
}
```
- `me` はトークンがあり、その分母の記録があるときだけ返す
- `top` は Cache API で 30 秒キャッシュする（D1 の読み取りを節約）。`me` はキャッシュしない

## `GET /api/me` — 自分の情報

→ `200 { "code": "M4XW9R", "bests": { "2": 9, "319": 842, ... } }`
