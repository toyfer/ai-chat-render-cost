# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1018-aws (x64)` (4 vCPU, Intel(R) Xeon(R) 6975P-C)
- Chromium: `159.0.8154.6`
- Conversation History: 40 turns (80 messages)
- Streaming Payload: 2000 chars (134 chunks, 20ms interval)

### Installed Package Versions

- `@ai-markdown/react`: `3.7.0`
- `@incremark/react`: `1.0.2`
- `@streamdown/code`: `2.0.1`
- `@streamdown/math`: `1.0.4`
- `esbuild`: `0.25.12`
- `katex`: `0.16.47`
- `playwright`: `1.65.2`
- `react`: `19.3.1`
- `react-dom`: `19.3.1`
- `react-markdown`: `10.1.0`
- `remark-gfm`: `4.0.1`
- `stream-md`: `0.2.0`
- `streamdown`: `2.8.1`

## CPU 4x Slowdown (Mobile-class Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.36 | 135 | 1168.4 | 191.9 | 0 | 1 | 181.6 |
| streamdown | 1959.9 KB | 5,742 | 32.80 | 135 | 2534.3 | 234.7 | 3 | 4 | 459.3 |
| ai-markdown | 385.1 KB | 3,880 | 18.16 | 135 | 1875.9 | 206.8 | 1 | 2 | 411.1 |
| stream-md | 81.4 KB | 3,069 | 8.42 | 135 | 1090.6 | 196.6 | 0 | 1 | 305.3 |
| incremark | 2710.1 KB | 8,276 | 32.18 | 135 | 14876.0 | 285.6 | 5 | 7 | 507.9 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 765.0 | 410.8 | 0 | 0 | 104.6 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 162.3 | 81.1 | 0 | 0 | 100.3 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 141.4 | 29.1 | 0 | 1 | 96.4 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.32 | 135 | 332.1 | 61.9 | 0 | 0 | 51.4 |
| streamdown | 1959.9 KB | 5,742 | 34.00 | 135 | 687.5 | 81.0 | 1 | 2 | 125.0 |
| ai-markdown | 385.1 KB | 3,880 | 18.92 | 135 | 526.8 | 66.7 | 0 | 1 | 101.0 |
| stream-md | 81.4 KB | 3,069 | 8.42 | 135 | 293.1 | 70.8 | 0 | 0 | 79.8 |
| incremark | 2710.1 KB | 8,276 | 32.36 | 135 | 3534.5 | 78.8 | 2 | 1 | 128.0 |
| react-plain | 71.3 KB | 134 | 2.86 | 135 | 231.7 | 123.7 | 0 | 0 | 27.0 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 52.3 | 21.7 | 0 | 0 | 26.4 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 52.4 | 7.4 | 0 | 0 | 26.6 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
