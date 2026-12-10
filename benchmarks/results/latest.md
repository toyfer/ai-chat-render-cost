# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1020-azure (x64)` (4 vCPU, AMD EPYC 7763 64-Core Processor)
- Chromium: `159.0.8154.6`
- Conversation History: 40 turns (80 messages)
- Streaming Payload: 2000 chars (134 chunks, 20ms interval)

### Installed Package Versions

- `@ai-markdown/react`: `3.8.1`
- `@incremark/react`: `1.0.2`
- `@streamdown/code`: `2.0.1`
- `@streamdown/math`: `1.1.0`
- `esbuild`: `0.25.12`
- `katex`: `0.16.47`
- `playwright`: `1.65.2`
- `react`: `19.3.1`
- `react-dom`: `19.3.1`
- `react-markdown`: `10.1.0`
- `remark-gfm`: `4.0.1`
- `stream-md`: `0.2.0`
- `streamdown`: `2.8.2`

## CPU 4x Slowdown (Mobile-class Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.34 | 135 | 1522.9 | 224.9 | 0 | 1 | 227.8 |
| streamdown | 1964.2 KB | 5,784 | 32.41 | 135 | 3239.5 | 268.5 | 3 | 4 | 605.4 |
| ai-markdown | 384.9 KB | 3,880 | 17.10 | 135 | 2244.8 | 229.7 | 1 | 3 | 470.5 |
| stream-md | 81.4 KB | 3,069 | 8.45 | 135 | 1051.4 | 182.7 | 0 | 1 | 331.2 |
| incremark | 2710.4 KB | 8,276 | 31.71 | 135 | 18395.6 | 464.4 | 7 | 9 | 619.1 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 928.3 | 525.0 | 0 | 1 | 103.5 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 182.0 | 94.0 | 0 | 1 | 112.6 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 155.9 | 31.3 | 0 | 1 | 102.1 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.32 | 135 | 375.6 | 54.9 | 0 | 0 | 57.2 |
| streamdown | 1964.2 KB | 5,784 | 34.39 | 135 | 852.4 | 82.9 | 1 | 2 | 150.9 |
| ai-markdown | 384.9 KB | 3,880 | 18.89 | 135 | 579.3 | 61.1 | 0 | 1 | 119.8 |
| stream-md | 81.4 KB | 3,069 | 8.45 | 135 | 287.2 | 58.3 | 0 | 0 | 91.5 |
| incremark | 2710.4 KB | 8,276 | 32.35 | 135 | 4181.4 | 86.1 | 2 | 2 | 156.4 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 252.3 | 132.3 | 0 | 0 | 32.4 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 52.5 | 24.0 | 0 | 0 | 29.9 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 49.0 | 8.4 | 0 | 0 | 27.9 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
