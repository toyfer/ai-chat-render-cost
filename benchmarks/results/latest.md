# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1020-azure (x64)` (4 vCPU, AMD EPYC 7763 64-Core Processor)
- Chromium: `159.0.8154.6`
- Conversation History: 40 turns (80 messages)
- Streaming Payload: 2000 chars (134 chunks, 20ms interval)

### Installed Package Versions

- `@ai-markdown/react`: `3.6.0`
- `@incremark/react`: `1.0.2`
- `@streamdown/code`: `2.0.1`
- `@streamdown/math`: `1.0.4`
- `esbuild`: `0.25.12`
- `katex`: `0.16.47`
- `playwright`: `1.65.1`
- `react`: `19.3.1`
- `react-dom`: `19.3.1`
- `react-markdown`: `10.1.0`
- `remark-gfm`: `4.0.1`
- `stream-md`: `0.2.0`
- `streamdown`: `2.8.1`

## CPU 4x Slowdown (Mobile-class Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.5 KB | 937 | 12.32 | 135 | 1788.3 | 264.5 | 0 | 1 | 275.8 |
| streamdown | 1950.3 KB | 5,742 | 27.97 | 135 | 5229.8 | 367.5 | 14 | 13 | 873.2 |
| ai-markdown | 381.2 KB | 3,880 | 18.76 | 135 | 3125.8 | 295.5 | 2 | 3 | 657.8 |
| stream-md | 81.4 KB | 3,069 | 8.43 | 135 | 1624.6 | 263.3 | 0 | 1 | 488.1 |
| incremark | 2709.9 KB | 8,276 | 30.89 | 135 | 19792.6 | 544.4 | 6 | 9 | 857.7 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 1253.8 | 626.2 | 0 | 1 | 195.6 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 234.9 | 99.4 | 0 | 1 | 158.3 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 204.0 | 33.7 | 0 | 1 | 181.4 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.5 KB | 937 | 12.29 | 135 | 481.1 | 72.0 | 0 | 0 | 81.0 |
| streamdown | 1950.3 KB | 5,742 | 33.20 | 135 | 1126.8 | 107.9 | 1 | 2 | 198.1 |
| ai-markdown | 381.2 KB | 3,880 | 23.56 | 135 | 729.3 | 73.7 | 0 | 1 | 159.1 |
| stream-md | 81.4 KB | 3,069 | 8.44 | 135 | 395.3 | 79.6 | 0 | 0 | 120.4 |
| incremark | 2709.9 KB | 8,276 | 32.21 | 135 | 4354.1 | 96.4 | 2 | 3 | 204.7 |
| react-plain | 71.3 KB | 134 | 2.84 | 135 | 343.7 | 160.7 | 0 | 0 | 50.8 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 66.4 | 24.5 | 0 | 0 | 49.3 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 62.1 | 8.8 | 0 | 0 | 45.3 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
