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
| react-markdown | 120.6 KB | 937 | 12.32 | 135 | 1520.9 | 233.0 | 0 | 1 | 229.2 |
| streamdown | 1951.1 KB | 5,742 | 36.88 | 135 | 3512.4 | 269.1 | 7 | 6 | 622.2 |
| ai-markdown | 381.8 KB | 3,880 | 24.57 | 135 | 2349.1 | 227.4 | 1 | 2 | 510.2 |
| stream-md | 81.4 KB | 3,069 | 8.45 | 135 | 1140.1 | 178.5 | 0 | 1 | 335.4 |
| incremark | 2710.1 KB | 8,276 | 31.36 | 135 | 15886.6 | 419.1 | 7 | 9 | 664.4 |
| react-plain | 71.3 KB | 134 | 2.86 | 135 | 866.9 | 469.7 | 0 | 0 | 120.5 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 155.8 | 75.1 | 0 | 0 | 103.5 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 141.8 | 26.6 | 0 | 1 | 97.0 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.30 | 135 | 310.2 | 47.8 | 0 | 0 | 49.0 |
| streamdown | 1951.1 KB | 5,742 | 34.10 | 135 | 792.3 | 70.5 | 1 | 2 | 141.0 |
| ai-markdown | 381.8 KB | 3,880 | 15.20 | 135 | 565.1 | 62.9 | 0 | 1 | 104.4 |
| stream-md | 81.4 KB | 3,069 | 8.44 | 135 | 291.7 | 53.2 | 0 | 0 | 84.4 |
| incremark | 2710.1 KB | 8,276 | 32.35 | 135 | 3529.7 | 68.6 | 2 | 1 | 146.9 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 213.2 | 107.8 | 0 | 0 | 29.7 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 46.4 | 18.7 | 0 | 0 | 28.0 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 42.7 | 6.6 | 0 | 0 | 27.2 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
