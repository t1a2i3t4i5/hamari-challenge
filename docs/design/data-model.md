# データモデル（D1）

[← 設計書の目次へ](../design.md)

## テーブル定義

```sql
-- ユーザー（名前は持たない）
CREATE TABLE users (
  id            TEXT PRIMARY KEY,          -- UUID。内部用で、API には出さない
  token_hash    TEXT NOT NULL UNIQUE,      -- SHA-256(token) の hex。トークン本体は保存しない
  code          TEXT NOT NULL UNIQUE,      -- 表示用 ID（6 文字）。例: K7Q2PX
  ip_hash       TEXT NOT NULL,             -- 作成元 IP のハッシュ（作成数制限用）
  created_at    INTEGER NOT NULL           -- unix ms
);
CREATE INDEX idx_users_ip_created ON users (ip_hash, created_at);

-- 自己ベスト（ユーザー × 分母で 1 行）
CREATE TABLE best_records (
  user_id       TEXT NOT NULL REFERENCES users(id),
  denominator   INTEGER NOT NULL,          -- 2/99/199/319/349/399
  hamari        INTEGER NOT NULL,          -- 当たりを含む回転数
  achieved_at   INTEGER NOT NULL,          -- unix ms、同記録の順位決定に使う
  PRIMARY KEY (user_id, denominator)
);
CREATE INDEX idx_best_rank ON best_records (denominator, hamari DESC, achieved_at ASC);

-- 分母ごとの累計（任意。サイトの「総回転数」表示用）
CREATE TABLE stats (
  denominator   INTEGER PRIMARY KEY,
  total_spins   INTEGER NOT NULL DEFAULT 0, -- 全ユーザーの累計回転数
  total_plays   INTEGER NOT NULL DEFAULT 0  -- 「回す」が押された回数
);
```

## 表示用 ID（`code`）

- 文字種: 紛らわしい文字（`0` `O` `1` `I`）を除いた英大文字・数字 32 種
  - `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`
- 長さ: 6 文字（32^6 ≒ 10 億通り）
- 採番: `crypto.getRandomValues` で生成し、`UNIQUE` に衝突したら再生成（最大 5 回）
- 表示: 先頭に `#` を付ける（`#K7Q2PX`）

## 主なクエリ

### 自己ベスト更新（1 クエリ）

```sql
INSERT INTO best_records (user_id, denominator, hamari, achieved_at)
VALUES (?1, ?2, ?3, ?4)
ON CONFLICT (user_id, denominator) DO UPDATE
SET hamari = excluded.hamari, achieved_at = excluded.achieved_at
WHERE excluded.hamari > best_records.hamari;
```

### 自分の順位

```sql
SELECT COUNT(*) + 1 AS rank
FROM best_records
WHERE denominator = ?1
  AND (hamari > ?2 OR (hamari = ?2 AND achieved_at < ?3));
```

### ランキング上位

```sql
SELECT u.code, b.hamari, b.achieved_at
FROM best_records b
JOIN users u ON u.id = b.user_id
WHERE b.denominator = ?1
ORDER BY b.hamari DESC, b.achieved_at ASC
LIMIT 100;
```
