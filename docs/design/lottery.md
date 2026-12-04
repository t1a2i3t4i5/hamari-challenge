# 抽選ロジック

[← 設計書の目次へ](../design.md)

- 乱数は `crypto.getRandomValues`（Workers 標準）
- 剰余による偏りを避けるため、棄却サンプリングを使う
- `getRandomValues` を 1 回転ごとに呼ぶと呼び出しのオーバーヘッドが回転数分かかるので、1,024 個まとめて取って順に使う
- 上限（100,000 回転）をコードに入れる

```ts
const MAX_SPINS = 100_000;
const BATCH = 1024;

// 当たるまでの回転数を返す。上限に達したら null（記録しない）
function spinUntilHit(d: number): number | null {
  const limit = Math.floor(0x1_0000_0000 / d) * d; // d の倍数で切る（d=2 なら棄却なし）
  const buf = new Uint32Array(BATCH);
  let i = BATCH; // 最初の 1 回で埋める
  let n = 0;
  while (n < MAX_SPINS) {
    // 1 回転分: limit 未満の値が出るまで引き直す（棄却サンプリング）
    let v: number;
    do {
      if (i === BATCH) { crypto.getRandomValues(buf); i = 0; }
      v = buf[i++];
    } while (v >= limit);
    n++;
    if (v % d === 0) return n; // ちょうど確率 1/d
  }
  return null; // 上限で打ち切り。当たっていないので記録にしない
}
```

- 戻り値 `n` は当たりを含む回転数。`P(X ≥ n) = (1 - 1/d)^(n-1)` なので、[要件の F7](requirements.md#機能) の珍しさの式と合う
- 上限を超える確率は 1/399 でも `(398/399)^100000 ≈ e^-250` で、事実上ゼロ
- それでも上限に達したときは `null` を返し、API は `5xx` を返して記録しない。100,000 を返すと、当たっていないのに 100,000 回転の記録としてランキング 1 位になってしまうため
- CPU 時間は Free の 10ms 制限に収まる見込み。**要計測**: 1/399 で 3,000 回転（上位 0.05% 程度）のときの CPU 時間を `wrangler dev` などで測る
- 1 回あたり 1 乱数で済ませたい場合は、幾何分布の逆関数法 `ceil(log(U) / log(1 - 1/d))` も使える。ただし浮動小数の扱いの説明が必要になるので、v1 は上の素直な方式でいく
