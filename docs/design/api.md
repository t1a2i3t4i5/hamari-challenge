# API

[← 設計書の目次へ](../design.md)

## 共通

- ベース: `/api`（静的ファイルと同じ Worker・同じオリジン。[構成](architecture.md)）
- 認証: `Authorization: Bearer <token>`
- エラー: `{ "error": { "code": "RATE_LIMITED", "message": "..." } }`
- `probability` はすべて **0〜1 の比率**（その回転数以上ハマる確率 `(1 - 1/d)^(n-1)`）。画面で % に直して表示する
- 分母の許可リストは [要件の F2](requirements.md#機能) が正本。実装では API の許可リストと画面のタブを同じ定数から作る

| エンドポイント | 認証 | 用途 |
|----------------|------|------|
| `POST /api/users` | 不要 | ユーザー作成（初回の「回す」で自動的に呼ぶ） |
| `POST /api/spin` | 必須 | 抽選 |
| `GET /api/ranking` | 任意 | ランキング |
| `GET /api/me` | 必須 | 自分の情報（ページを開いたときに呼ぶ） |

### エラーコード

| ステータス | `code` | 意味 |
|------------|--------|------|
| `400` | `BAD_REQUEST` | 分母が許可リストにない、トークンの形式が不正など |
| `401` | `INVALID_TOKEN` | トークンの形式は正しいが、対応するユーザーがいない。**クライアントがトークンを失効扱いにしてよいのはこのときだけ** |
| `401` | `UNAUTHORIZED` | `Authorization` ヘッダーがない |
| `403` | `TURNSTILE_FAILED` | Turnstile の検証に失敗 |
| `429` | `RATE_LIMITED` | 頻度制限・作成数制限 |
| `5xx` | `INTERNAL` | サーバ側の障害（D1 の無料枠超過を含む） |

## `POST /api/users` — ユーザー作成

初回の「回す」でクライアントが自動的に呼ぶ。ユーザーが入力するものはない（[ユーザー動線](user-flow.md)）。
トークンはクライアントが作って送る。同じトークンで再送すると既存ユーザーを返す（冪等）。

リクエスト
```json
{ "turnstileToken": "...", "token": "base64url(32bytes)" }
```
レスポンス `201`（新規作成）/ `200`（そのトークンのユーザーが既にいる）
```json
{ "code": "K7Q2PX" }
```
処理
1. `token` が base64url の 43 文字（32 バイト）か確認。違えば `400`
2. Turnstile を siteverify で検証。失敗したら `403`
   - `success` に加えて、`hostname` が自サイトか、`action` が `create-user` かも確認する
   - `remoteip` に接続元 IP を渡す
3. `token_hash` のユーザーが既にいれば、その `code` を `200` で返す（作成数には数えない）
4. 同一 `ip_hash` の直近 1 時間の作成数（`user_creations`）が上限（仮: 5）なら `429`
   - 数えてから挿入するので、同時に来たリクエストでわずかに上限を超えることがある。上限は目安なので許容する
5. 表示用 ID を採番（[データモデル](data-model.md#表示用-idcode)）
6. `users` と `user_creations` に挿入して `201`

## `POST /api/spin` — 抽選

リクエスト
```json
{ "denominator": 319 }
```
レスポンス `200`（自己ベストを更新したとき）
```json
{
  "denominator": 319,
  "hamari": 842,
  "probability": 0.0713,
  "isNewBest": true,
  "best": 842,
  "rank": 12
}
```
レスポンス `200`（更新しなかったとき）
```json
{
  "denominator": 319,
  "hamari": 120,
  "probability": 0.688,
  "isNewBest": false
}
```
- `best` と `rank` は更新したときだけ返す。更新しなかったときは、クライアントが `GET /api/me` や前回の結果で持っている値を表示し続ける（読み取りを増やさないため）
- `rank` は 100 位より下なら `null`（画面では「圏外」）

処理（D1 を使わないチェックを先に置く）
1. リクエストを検証。分母が許可リストになければ `400`
2. IP の頻度制限（Rate Limiting binding のみ。D1 は使わない）。超過したら `429`
3. トークン認証。ヘッダーがなければ `401 UNAUTHORIZED`、ユーザーがいなければ `401 INVALID_TOKEN`
4. user_id の頻度制限。超過したら `429`（[認証・不正対策](security.md#頻度制限)）
5. 抽選（[抽選ロジック](lottery.md)）
6. 自己ベスト更新（[データモデル](data-model.md#自己ベスト更新1-クエリ)）。失敗したら `5xx`（結果は記録されない）
7. 更新したら（`meta.changes === 1`）、キャッシュ済みの上位 100 件から順位を出して返す（[データモデル](data-model.md#自分の順位)）

## `GET /api/ranking?d=319` — ランキング

レスポンス `200`
```json
{
  "denominator": 319,
  "top": [
    { "rank": 1, "code": "K7Q2PX", "hamari": 2410, "probability": 0.00052, "achievedAt": 1764300000000 }
  ],
  "me": { "rank": null, "code": "M4XW9R", "hamari": 842 }
}
```
- `me` はトークンがあり、その分母の記録があるときだけ返す。`rank` は 100 位より下なら `null`
- `top` は Cache API で 60 秒キャッシュする（D1 の読み取りを節約）
  - キャッシュするのは `top` だけ。キャッシュのキーは分母だけで、`Authorization` は含めない。`me` は毎回作る
  - Cache API のキャッシュはデータセンターごとに分かれる。D1 の読み取りは「アクセスのあるデータセンターの数 × 分母の数」の単位で発生する

## `GET /api/me` — 自分の情報

ページを開いたとき、`code` 付きのトークンがあれば呼ぶ（[ユーザー動線](user-flow.md#ページを開いたとき)）。トークンの有効確認と、分母タブごとの自己ベスト表示に使う。

→ `200 { "code": "M4XW9R", "bests": { "2": 9, "319": 842, ... } }`
