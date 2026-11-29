# データモデル（D1）

[← 設計書の目次へ](../design.md)

## テーブル定義

```sql
-- ユーザー（名前は持たない）
CREATE TABLE users (
  id            TEXT PRIMARY KEY,          -- UUID。内部用で、API には出さない
  token_hash    TEXT NOT NULL UNIQUE,      -- SHA-256(token) の hex。トークン本体は保存しない
  code          TEXT NOT NULL UNIQUE,      -- 表示用 ID（6 文字）。例: K7Q2PX
  created_at    INTEGER NOT NULL           -- unix ms
);

-- ユーザー作成の記録（IP ごとの作成数制限だけに使う。1 時間で消す）
CREATE TABLE user_creations (
  ip_hash       TEXT NOT NULL,             -- HMAC-SHA256(secret, IP)。下の「IP の扱い」参照
  created_at    INTEGER NOT NULL           -- unix ms
);
CREATE INDEX idx_user_creations_ip ON user_creations (ip_hash, created_at);

-- 自己ベスト（ユーザー × 分母で 1 行）
CREATE TABLE best_records (
  user_id       TEXT NOT NULL REFERENCES users(id),
  denominator   INTEGER NOT NULL,          -- 分母（一覧は requirements.md の F2）
  code          TEXT NOT NULL,             -- users.code の複製。ランキング取得で JOIN しないため（code は変わらない）
  hamari        INTEGER NOT NULL,          -- 当たりを含む回転数
  achieved_at   INTEGER NOT NULL,          -- unix ms、同記録の順位決定に使う
  PRIMARY KEY (user_id, denominator)
);
CREATE INDEX idx_best_rank ON best_records (denominator, hamari DESC, achieved_at ASC);
```

- v0.2 にあった `stats`（分母ごとの累計回転数）は v1 ではなくした。1 回転ごとに 1 行書き込むため、D1 の書き込みの大半を占めていた（[無料枠の見積もり](free-tier.md)）
- v0.2 で `users` にあった `ip_hash` は `user_creations` に分けた。古い行ごと消せるようにするため

## 表示用 ID（`code`）

- 文字種: 紛らわしい文字（`0` `O` `1` `I`）を除いた英大文字・数字 32 種
  - `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`
- 長さ: 6 文字（32^6 ≒ 10 億通り）
- 採番: `crypto.getRandomValues` で生成し、`UNIQUE` に衝突したら再生成（最大 5 回）
- 表示: 先頭に `#` を付ける（`#K7Q2PX`）

## IP の扱い

- 保存するのは `HMAC-SHA256(IP_HASH_SECRET, IP)` の hex だけ。`IP_HASH_SECRET` は Workers の Secret に置く
  - 塩なしの SHA-256 だと、IPv4 は約 43 億通りしかないので総当たりで元の IP に戻せてしまう
- IPv6 は `/64` に丸めてから計算する（アドレスの下位を変えるだけで制限を回避できるため）
- `user_creations` の行は Cron Trigger（1 時間ごと）で、作成から 1 時間を過ぎたものを削除する。IP 由来の値は最長でも約 2 時間で消える

## 主なクエリ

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

- `idx_best_rank` を使い、読み取りは約 100 行で済む
- 結果は Cache API で 60 秒キャッシュし、ランキング画面と、抽選後の順位計算の両方で使う（[API](api.md)）

### 自分の順位

- `COUNT(*)` で数える方式はやめた。自分より上の行をすべて走査するので、ユーザーが増えると D1 の読み取りが膨らむ（1 万人いる分母で下位の人が更新するたびに約 1 万行）
- 代わりに、キャッシュ済みの上位 100 件と自分の記録を比べて順位を出す。**100 位より下なら「圏外」とし、順位の数字は出さない**
- 比べ方: 上位 100 件のうち、自分以外で `hamari` が自分より大きい、または同じで `achieved_at` が早い件数 + 1。101 以上なら圏外
- キャッシュは最大 60 秒古いので、直前の他人の更新が反映されていないことがある（許容する）
