# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1018-aws (x64)` (4 vCPU, Intel(R) Xeon(R) 6975P-C)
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
| react-markdown | 120.6 KB | 937 | 12.31 | 135 | 1413.3 | 221.0 | 0 | 1 | 191.7 |
| streamdown | 1951.1 KB | 5,742 | 37.07 | 135 | 2881.8 | 239.6 | 5 | 6 | 472.5 |
| ai-markdown | 381.6 KB | 3,880 | 24.56 | 135 | 1817.6 | 209.6 | 1 | 2 | 389.6 |
| stream-md | 81.4 KB | 3,069 | 8.41 | 135 | 921.1 | 165.1 | 0 | 1 | 279.1 |
| incremark | 2710.1 KB | 8,276 | 32.16 | 135 | 14696.1 | 290.3 | 3 | 7 | 494.6 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 819.2 | 420.5 | 0 | 0 | 106.5 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 154.9 | 78.7 | 0 | 0 | 105.0 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 144.8 | 28.1 | 0 | 1 | 102.1 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.32 | 135 | 349.0 | 65.1 | 0 | 0 | 56.0 |
| streamdown | 1951.1 KB | 5,742 | 34.07 | 135 | 814.3 | 91.4 | 1 | 2 | 132.0 |
| ai-markdown | 381.6 KB | 3,880 | 15.19 | 135 | 550.0 | 66.7 | 0 | 1 | 112.8 |
| stream-md | 81.4 KB | 3,069 | 8.42 | 135 | 311.1 | 75.5 | 0 | 0 | 82.8 |
| incremark | 2710.1 KB | 8,276 | 32.37 | 135 | 3657.0 | 95.1 | 1 | 1 | 146.0 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 262.2 | 131.9 | 0 | 0 | 33.6 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 62.9 | 20.8 | 0 | 0 | 36.7 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 59.5 | 7.2 | 0 | 0 | 31.4 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
