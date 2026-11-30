# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1020-azure (x64)` (4 vCPU, AMD EPYC 7763 64-Core Processor)
- Chromium: `159.0.8154.6`
- Conversation History: 40 turns (80 messages)
- Streaming Payload: 2000 chars (134 chunks, 20ms interval)

### Installed Package Versions

- `@ai-markdown/react`: `3.6.1`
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
| react-markdown | 120.5 KB | 937 | 12.32 | 135 | 1269.9 | 185.0 | 0 | 1 | 203.1 |
| streamdown | 1950.3 KB | 5,742 | 30.43 | 135 | 3299.5 | 240.6 | 6 | 6 | 531.2 |
| ai-markdown | 381.3 KB | 3,880 | 25.41 | 135 | 1918.2 | 209.8 | 1 | 2 | 406.8 |
| stream-md | 81.4 KB | 3,069 | 8.43 | 135 | 894.9 | 158.8 | 0 | 1 | 309.4 |
| incremark | 2709.9 KB | 8,276 | 31.90 | 135 | 17274.8 | 426.9 | 6 | 9 | 557.1 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 865.8 | 510.0 | 0 | 1 | 93.4 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 147.9 | 81.1 | 0 | 1 | 94.6 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 138.2 | 28.1 | 0 | 1 | 91.9 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.5 KB | 937 | 12.32 | 135 | 353.9 | 48.9 | 0 | 0 | 57.4 |
| streamdown | 1950.3 KB | 5,742 | 34.03 | 135 | 889.7 | 67.5 | 1 | 2 | 137.6 |
| ai-markdown | 381.3 KB | 3,880 | 15.21 | 135 | 527.0 | 54.3 | 0 | 1 | 111.8 |
| stream-md | 81.4 KB | 3,069 | 8.42 | 135 | 260.4 | 56.1 | 0 | 0 | 86.4 |
| incremark | 2709.9 KB | 8,276 | 32.37 | 135 | 4053.6 | 79.6 | 2 | 2 | 143.5 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 254.8 | 135.7 | 0 | 0 | 32.1 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 51.7 | 23.0 | 0 | 0 | 31.7 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 45.4 | 7.4 | 0 | 0 | 30.9 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
