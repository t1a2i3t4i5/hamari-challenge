# 抽選ロジック

[← 設計書の目次へ](../design.md)

- 乱数は `crypto.getRandomValues`（Workers 標準）
- 剰余による偏りを避けるため、棄却サンプリングを使う

```ts
function hitOnce(d: number): boolean {
  const limit = Math.floor(0x1_0000_0000 / d) * d; // d の倍数で切る
  const buf = new Uint32Array(1);
  for (;;) {
    crypto.getRandomValues(buf);
    if (buf[0] < limit) return buf[0] % d === 0;
  }
}

function spinUntilHit(d: number): number {
  let n = 0;
  do { n++; } while (!hitOnce(d));
  return n;
}
```

- 1/399 で数千回転のループになっても CPU 時間は数 ms で、Free の 10ms 制限に収まる見込み（要計測）
- 安全のため上限を設ける（仮: 100,000 回転。超えたら打ち切ってその値を返す。発生確率は事実上ゼロ）
- 1 回あたり 1 乱数で済ませたい場合は、幾何分布の逆関数法 `ceil(log(U) / log(1 - 1/d))` も使える。ただし浮動小数の扱いの説明が必要になるので、v1 は上の素直な方式でいく
