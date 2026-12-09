# Automated Benchmark Results

Headless Chromium (mobile viewport `390x844`, software rendering) 上で、同じ40往復の会話履歴がある状態から新規ストリーミング応答を受信し、完了後に履歴をスクロールした際の実測値です。各条件3回実行の中央値を記載しています。

## Environment & Versions

- Node.js: `v22.23.5`
- OS / CPU: `linux 7.0.0-1018-aws (x64)` (4 vCPU, Intel(R) Xeon(R) 6975P-C)
- Chromium: `159.0.8154.6`
- Conversation History: 40 turns (80 messages)
- Streaming Payload: 2000 chars (134 chunks, 20ms interval)

### Installed Package Versions

- `@ai-markdown/react`: `3.8.1`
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
| react-markdown | 120.6 KB | 937 | 12.32 | 135 | 1314.3 | 217.2 | 0 | 1 | 188.9 |
| streamdown | 1959.9 KB | 5,742 | 32.36 | 135 | 2607.3 | 255.3 | 3 | 4 | 477.1 |
| ai-markdown | 384.9 KB | 3,880 | 18.88 | 135 | 1852.5 | 212.9 | 1 | 1 | 393.6 |
| stream-md | 81.4 KB | 3,069 | 8.40 | 135 | 953.8 | 170.4 | 0 | 1 | 276.2 |
| incremark | 2710.1 KB | 8,276 | 32.15 | 135 | 14577.2 | 271.4 | 4 | 7 | 468.1 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 745.3 | 401.8 | 0 | 0 | 97.6 |
| react-eco | 71.3 KB | 134 | 2.93 | 9 | 154.4 | 80.0 | 0 | 0 | 97.3 |
| vanilla-eco | 3.5 KB | 134 | 1.83 | 9 | 138.2 | 27.5 | 0 | 1 | 86.2 |

## CPU 1x (No Throttling)

| Mode | Bundle (gzip) | Live DOM Elements | Heap (MB) | DOM Commits | Stream Task (ms) | Layout+Style (ms) | Dropped Frames (>25ms) | LoAF Count | Scroll Task (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| react-markdown | 120.6 KB | 937 | 12.33 | 135 | 298.6 | 60.0 | 0 | 0 | 45.4 |
| streamdown | 1959.9 KB | 5,742 | 29.85 | 135 | 634.6 | 75.9 | 1 | 2 | 110.2 |
| ai-markdown | 384.9 KB | 3,880 | 18.89 | 135 | 435.1 | 59.8 | 0 | 1 | 90.5 |
| stream-md | 81.4 KB | 3,069 | 8.43 | 135 | 223.8 | 59.1 | 0 | 0 | 67.8 |
| incremark | 2710.1 KB | 8,276 | 32.37 | 135 | 3516.7 | 81.0 | 1 | 1 | 120.4 |
| react-plain | 71.3 KB | 134 | 2.87 | 135 | 210.6 | 113.1 | 0 | 0 | 26.9 |
| react-eco | 71.3 KB | 134 | 2.92 | 9 | 52.1 | 22.3 | 0 | 0 | 27.0 |
| vanilla-eco | 3.5 KB | 134 | 1.82 | 9 | 51.1 | 8.3 | 0 | 0 | 26.8 |

## Notes on Fairness

- 過去履歴の80メッセージは全React方式で `React.memo` により固定しており、親の更新で過去メッセージが再レンダリングされない実装にしています。
- Bundleサイズは各エントリを `esbuild` で単一IIFEバンドルにした値です（本番アプリでコード分割される動的言語定義などもすべて含むため、実際のアプリでは初期ロードサイズは小さくなります）。
- ヘッドレス環境のためGPUコンポジットの消費電力自体は測定対象外ですが、バッテリー消費の主要因となるメインスレッド稼働時間（`TaskDuration`）、レイアウト・スタイル再計算コスト、DOM要素数を比較しています。
