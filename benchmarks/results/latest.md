# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1020-azure (x64)` (4 vCPU, AMD EPYC 7763 64-Core Processor)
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
| react-markdown | 120.6 KB | 937 | 12.34 | 135 | 1474.2 | 212.3 | 0 | 1 | 226.4 |
| streamdown | 1951.1 KB | 5,742 | 36.61 | 135 | 3758.9 | 272.2 | 6 | 7 | 624.8 |
| ai-markdown | 381.8 KB | 3,880 | 22.53 | 135 | 2263.5 | 236.0 | 1 | 2 | 458.5 |
| stream-md | 81.4 KB | 3,069 | 8.42 | 135 | 1053.8 | 181.2 | 0 | 1 | 352.0 |
| incremark | 2710.1 KB | 8,276 | 31.72 | 135 | 18321.2 | 473.2 | 8 | 9 | 611.7 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 909.9 | 527.8 | 0 | 1 | 106.1 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 178.0 | 90.7 | 0 | 1 | 105.5 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 156.0 | 31.7 | 0 | 1 | 97.5 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.29 | 135 | 370.5 | 53.6 | 0 | 0 | 57.3 |
| streamdown | 1951.1 KB | 5,742 | 34.07 | 135 | 932.0 | 83.1 | 1 | 2 | 143.5 |
| ai-markdown | 381.8 KB | 3,880 | 15.23 | 135 | 577.0 | 60.7 | 0 | 1 | 115.2 |
| stream-md | 81.4 KB | 3,069 | 8.46 | 135 | 269.2 | 53.4 | 0 | 0 | 88.5 |
| incremark | 2710.1 KB | 8,276 | 32.25 | 135 | 4147.0 | 81.0 | 2 | 3 | 162.0 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 254.0 | 134.4 | 0 | 0 | 31.7 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 51.6 | 23.7 | 0 | 0 | 31.9 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 47.1 | 8.5 | 0 | 0 | 30.7 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
