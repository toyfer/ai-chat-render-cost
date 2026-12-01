# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1020-azure (x64)` (4 vCPU, AMD EPYC 9V74 80-Core Processor)
- Chromium: `159.0.8154.6`
- Conversation History: 40 turns (80 messages)
- Streaming Payload: 2000 chars (134 chunks, 20ms interval)

### Installed Package Versions

- `@ai-markdown/react`: `3.6.2`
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
| react-markdown | 120.5 KB | 937 | 12.31 | 135 | 1446.2 | 219.0 | 0 | 1 | 196.0 |
| streamdown | 1950.8 KB | 5,742 | 36.65 | 135 | 3231.5 | 240.1 | 6 | 6 | 505.3 |
| ai-markdown | 381.6 KB | 3,880 | 25.22 | 135 | 1835.1 | 197.6 | 1 | 2 | 403.2 |
| stream-md | 81.4 KB | 3,069 | 8.41 | 135 | 918.0 | 149.2 | 0 | 1 | 295.8 |
| incremark | 2709.9 KB | 8,276 | 32.17 | 135 | 15187.8 | 371.7 | 6 | 9 | 527.9 |
| react-plain | 71.3 KB | 134 | 2.89 | 135 | 792.3 | 434.4 | 0 | 0 | 100.6 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 158.2 | 77.3 | 0 | 0 | 104.4 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 138.8 | 28.3 | 0 | 1 | 94.0 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.5 KB | 937 | 12.32 | 135 | 291.8 | 45.6 | 0 | 0 | 46.0 |
| streamdown | 1950.8 KB | 5,742 | 34.05 | 135 | 755.6 | 68.3 | 1 | 2 | 119.5 |
| ai-markdown | 381.6 KB | 3,880 | 15.21 | 135 | 511.1 | 55.3 | 0 | 1 | 102.1 |
| stream-md | 81.4 KB | 3,069 | 8.42 | 135 | 269.7 | 51.2 | 0 | 0 | 81.0 |
| incremark | 2709.9 KB | 8,276 | 32.36 | 135 | 3481.7 | 67.5 | 2 | 1 | 133.8 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 227.8 | 112.3 | 0 | 0 | 33.1 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 47.1 | 19.2 | 0 | 0 | 28.8 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 43.3 | 6.8 | 0 | 0 | 29.8 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
