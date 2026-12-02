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
| react-markdown | 120.5 KB | 937 | 12.34 | 135 | 1420.1 | 209.4 | 0 | 1 | 221.9 |
| streamdown | 1951 KB | 5,742 | 30.32 | 135 | 3660.1 | 275.0 | 7 | 6 | 681.9 |
| ai-markdown | 381.6 KB | 3,880 | 22.65 | 135 | 2230.8 | 231.8 | 1 | 3 | 470.7 |
| stream-md | 81.4 KB | 3,069 | 8.43 | 135 | 1092.7 | 184.1 | 0 | 1 | 347.4 |
| incremark | 2710.1 KB | 8,276 | 32.03 | 135 | 18291.5 | 457.9 | 7 | 10 | 594.6 |
| react-plain | 71.3 KB | 134 | 2.88 | 135 | 891.4 | 510.6 | 0 | 1 | 103.2 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 172.5 | 91.5 | 0 | 1 | 98.3 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 157.1 | 32.3 | 0 | 1 | 100.7 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.5 KB | 937 | 12.32 | 135 | 374.5 | 55.2 | 0 | 0 | 58.3 |
| streamdown | 1951 KB | 5,742 | 34.08 | 135 | 921.5 | 80.5 | 1 | 2 | 143.9 |
| ai-markdown | 381.6 KB | 3,880 | 15.21 | 135 | 547.3 | 57.9 | 0 | 1 | 119.3 |
| stream-md | 81.4 KB | 3,069 | 8.42 | 135 | 275.7 | 57.0 | 0 | 0 | 89.5 |
| incremark | 2710.1 KB | 8,276 | 32.33 | 135 | 4103.4 | 83.7 | 2 | 2 | 151.7 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 252.7 | 133.7 | 0 | 0 | 31.7 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 54.5 | 24.1 | 0 | 0 | 32.2 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 50.2 | 8.5 | 0 | 0 | 32.9 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
