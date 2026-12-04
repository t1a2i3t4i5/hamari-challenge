# データモデル（D1）

[← 設計書の目次へ](../design.md)

## テーブル定義

```sql
-- ユーザー（名前は持たない）
CREATE TABLE users (
  id            INTEGER PRIMARY KEY,       -- 内部用で、API には出さない（rowid なので追加のインデックスなし）
  token_hash    TEXT NOT NULL UNIQUE,      -- SHA-256(デコードしたトークンの 32 バイト) の hex。トークン本体は保存しない
  code          TEXT NOT NULL UNIQUE,      -- 表示用 ID（6 文字）。例: K7Q2PX
  total_spins   INTEGER NOT NULL DEFAULT 0, -- 累計回転数（貢献の表示用）
  total_plays   INTEGER NOT NULL DEFAULT 0, -- 累計回数（「回す」を押した回数）
  created_at    INTEGER NOT NULL           -- unix ms
);

-- ユーザー作成の記録（IP ごとの作成数制限だけに使う。最長約 2 時間で消える）
CREATE TABLE user_creations (
  ip_hash       TEXT NOT NULL,             -- HMAC-SHA256(secret, IP)。下の「IP の扱い」参照
  created_at    INTEGER NOT NULL           -- unix ms
);
CREATE INDEX idx_user_creations_ip ON user_creations (ip_hash, created_at);

-- 自己ベスト（ユーザー × 分母で 1 行）
CREATE TABLE best_records (
  user_id       INTEGER NOT NULL REFERENCES users(id),
  denominator   INTEGER NOT NULL,          -- 分母（一覧は requirements.md の F2）
  code          TEXT NOT NULL,             -- users.code の複製。ランキング取得で JOIN しないため（code は変わらない）
  hamari        INTEGER NOT NULL,          -- 当たりを含む回転数
  achieved_at   INTEGER NOT NULL,          -- unix ms。同じ記録の人をランキングで並べる順に使う（順位は同じ）
  PRIMARY KEY (user_id, denominator)
);
-- code を含めたカバリングインデックス。ランキング取得で本体のテーブルを引かない
CREATE INDEX idx_best_rank ON best_records (denominator, hamari DESC, achieved_at ASC, code);

-- 生ログ（1 回の「回す」ごとに 1 行。誰が回したかは残さない）
CREATE TABLE spin_logs (
  id            INTEGER PRIMARY KEY,       -- rowid。集計はこの範囲で読む
  denominator   INTEGER NOT NULL,
  hamari        INTEGER NOT NULL,
  played_at     INTEGER NOT NULL           -- unix 秒を時単位に切り捨て（stats.md の「生ログ」）
);
-- インデックスは張らない（書き込みを 1 行に抑える）

-- 統計: 分母 × 区間ごとの件数（1 時間ごとに足し込む）
CREATE TABLE stats_histogram (
  denominator   INTEGER NOT NULL,
  bin           INTEGER NOT NULL,          -- 区間の番号（stats.md の「区間の切り方」）
  count         INTEGER NOT NULL,
  PRIMARY KEY (denominator, bin)
) WITHOUT ROWID;

-- 統計: 分母 × 日（日本時間）ごとの回数・回転数・最大ハマり
CREATE TABLE stats_daily (
  denominator   INTEGER NOT NULL,
  day           TEXT NOT NULL,             -- 'YYYY-MM-DD'（日本時間）
  plays         INTEGER NOT NULL,
  spins         INTEGER NOT NULL,
  max_hamari    INTEGER NOT NULL,
  PRIMARY KEY (denominator, day)
) WITHOUT ROWID;

-- 統計: 分母ごとの全期間の回数・回転数
CREATE TABLE stats_totals (
  denominator   INTEGER PRIMARY KEY,
  plays         INTEGER NOT NULL,
  spins         INTEGER NOT NULL
);

-- 集計の進み具合（マイグレーションで 2 行とも 0 で入れておく）
CREATE TABLE stats_meta (
  key           TEXT PRIMARY KEY,          -- 'last_log_id' / 'last_log_at'
  value         INTEGER NOT NULL
) WITHOUT ROWID;
INSERT INTO stats_meta (key, value) VALUES ('last_log_id', 0), ('last_log_at', 0);
```

- 統計まわりのテーブルの使い方は [統計](stats.md)
- `stats_histogram` / `stats_daily` / `stats_meta` は `WITHOUT ROWID` にして、主キーのほかにインデックスを持たない（足し込み 1 回の書き込みが 1 行で済む）。`stats_totals` は `INTEGER PRIMARY KEY`（rowid）なので同じく 1 行
- **統計まわりのテーブルも第 1 段階のマイグレーションで作っておく**（第 2 段階でスキーマを変えずに済む）

- v0.3 で `stats`（分母ごとの累計回転数）をなくしたが、v0.5 で生ログ + 1 時間ごとの集計として復活させた（目的が「データを集めて分布を見せる」ことだとはっきりしたため）
- v0.2 で `users` にあった `ip_hash` は `user_creations` に分けた。古い行ごと消せるようにするため
- `users.id` は v0.3 まで UUID の `TEXT PRIMARY KEY` だったが、`INTEGER PRIMARY KEY` にした。主キーのインデックスが 1 つ減り、ユーザー作成の書き込みが 1 行減る

## 表示用 ID（`code`）

- 文字種: 紛らわしい文字（`0` `O` `1` `I`）を除いた英大文字・数字 32 種
  - `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`
- 長さ: 6 文字（32^6 ≒ 10 億通り）
- 採番: `crypto.getRandomValues` で生成し、`code` の `UNIQUE` に衝突したら再生成（最大 5 回）
  - 再生成するのは `code` の衝突のときだけ。`token_hash` の衝突は `ON CONFLICT` で先に吸収する（[API](api.md#post-apiusers--ユーザー作成)）
- 表示: 先頭に `#` を付ける（`#K7Q2PX`）

## IP の扱い

- 保存するのは `HMAC-SHA256(IP_HASH_SECRET, IP)` の hex だけ。`IP_HASH_SECRET` は Workers の Secret に置く
  - 塩なしの SHA-256 だと、IPv4 は約 43 億通りしかないので総当たりで元の IP に戻せてしまう
- IPv6 は `/64` に丸めてから計算する（アドレスの下位を変えるだけで制限を回避できるため）
- `user_creations` の行は Cron Trigger（1 時間ごと）で、作成から 1 時間を過ぎたものを削除する。**IP 由来の値は最長でも約 2 時間で消える**
  - `DELETE FROM user_creations WHERE created_at < ?` はインデックスを使えず全件走査になるが、行は 1〜2 時間分しかないので許容する

## 主なクエリ

### ユーザー作成

```sql
INSERT INTO users (token_hash, code, created_at)
VALUES (?1, ?2, ?3)
ON CONFLICT (token_hash) DO NOTHING
RETURNING code;
```

- 行が返らなければ、そのトークンのユーザーは既にいる。`SELECT code FROM users WHERE token_hash = ?1` で既存の `code` を返す
- `code` の `UNIQUE` 違反はエラーになるので、`code` を作り直して再試行する
- 行が返ったときだけ `user_creations` に挿入する（作成数を水増ししない）。2 つの挿入はトランザクションにしない。`user_creations` の挿入に失敗しても、作成数が 1 少なく数えられるだけで害はない

### 抽選結果の記録（1 回の「回す」ごと）

次の 3 つを `db.batch()` で 1 往復・1 トランザクションにまとめる。

```sql
-- ?3 = unix 秒を 3600 で切り捨てた値
INSERT INTO spin_logs (denominator, hamari, played_at) VALUES (?1, ?2, ?3);

-- ?1 = 回転数、?2 = user_id（D1 では文ごとに bind() するので番号は文ごと）
UPDATE users SET total_spins = total_spins + ?1, total_plays = total_plays + 1
WHERE id = ?2
RETURNING total_spins, total_plays;

-- 自己ベスト更新（下の節）
```

- `total_spins` / `total_plays` にはインデックスがないので、`users` の更新は 1 行の書き込みで済む
- 3 文のどれかが失敗すれば、生ログ・累計・自己ベストはまとめて取り消されるので食い違わない
- この `UPDATE` は D1 の書き込みの半分を占める。引き換えに正確な貢献の表示が得られ、日単位の上限も書き込みを増やさずに足せる（[認証・不正対策](security.md#頻度制限)）

### 自己ベスト更新（1 クエリ）

```sql
INSERT INTO best_records (user_id, denominator, code, hamari, achieved_at)
VALUES (?1, ?2, ?3, ?4, ?5)
ON CONFLICT (user_id, denominator) DO UPDATE
SET hamari = excluded.hamari, achieved_at = excluded.achieved_at
WHERE excluded.hamari > best_records.hamari;
```

- 自己ベストを更新した（初めての記録を含む）かどうかは、D1 の結果の `meta.changes === 1` で判定する
- 更新しなかったときは `RETURNING` も行を返さない

### ランキング上位

```sql
SELECT code, hamari, achieved_at
FROM best_records
WHERE denominator = ?1
ORDER BY hamari DESC, achieved_at ASC
LIMIT 100;
```

- `idx_best_rank`（カバリングインデックス）だけで済み、読み取りは約 100 行（`meta.rows_read` で要計測）
- 結果は Cache API で **120 秒**キャッシュし、ランキング画面、抽選後の順位、`GET /api/me` の順位で使う（[API](api.md)）
- 他人の記録は最大 120 秒遅れて反映される

## 順位の付け方

- **同じ記録は同じ順位**（1, 2, 2, 4 …）。順位は「自分より `hamari` が大きい人数 + 1」
- 同じ記録の人の並び順は、先に出した人が上（`achieved_at` の昇順）。順位の数字は同じ
- ランキング一覧は 100 行まで。100 位の人と同じ記録の人が多いと、順位は 100 位でも一覧の 100 行に入らないことがある（その場合は一覧の下に「あなた」として固定表示する）

### 自分の順位

- `COUNT(*)` で数える方式はやめた。自分より上の行をすべて走査するので、ユーザーが増えると D1 の読み取りが膨らむ（1 万人いる分母で下位の人が更新するたびに約 1 万行）
- 代わりに、キャッシュ済みの上位 100 件と自分の記録を比べる
  - 上位 100 件のうち、自分以外（`code` で見分ける）で `hamari` が自分より大きい件数を数える
  - その件数が 100 未満なら、順位は件数 + 1
  - 100 件すべてが自分より大きければ「圏外」（`rank: null`）。順位の数字は出さない
- キャッシュは最大 120 秒古いので、直前の他人の更新が反映されていないことがある（許容する）
- 本人の記録はキャッシュより新しいことがあるので、ランキングを返すときにマージする（[API](api.md#get-apirankingd319--ランキング)）
