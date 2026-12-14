# TurboWarp-Visual-Tracking

<img src="assets/block-icon.svg" alt="" width="48" height="48">

[English](README.md) | 日本語

`turbowarp-extension-template` v0.4.0を元にした初期雛形です。現時点ではサンプルの挨拶ブロックのみ動作し、以下の機能は未実装です。

## できること

現時点では、テンプレート由来の動作確認用ブロック `hello [NAME]`、Vite のバンドル、API manifest、テスト、CI だけを備えています。同期・追跡・再構成は行いません。

## 実装予定

### 目的

カメラ姿勢追跡の共通基盤を提供するTurboWarp拡張として開発する。

### 実装内容

最初の provider の設計は[マーカートラッキング provider](docs/marker-tracking-provider.ja.md)にまとめてあります。既知サイズの平面 fiducial マーカーの 6-DoF 姿勢を扱うもので、以下の提案のうち**いま作って検証できる部分**です。SLAM ではなく、後続の system がそのまま使える境界を公開します。

- 特徴抽出providerを接続し、フレーム間・カメラ間の対応付けと特徴点追跡を行う。
- PnP / RANSAC / 三角測量 / 局所最適化によってカメラまたはrigの姿勢を推定する。
- 疎な地図、追跡品質、追跡喪失・再局在化を管理し、ARと再構成へ提供する。

### パッケージ間の関係

- camera-source: 内部校正と画像。
- time-space-sync: 撮影時刻の対応と固定rigの配置。
- 特徴抽出provider: 抽出と追跡をまとめて提供する実装も許容する。
- AR / photogrammetry: 姿勢と疎な地図の利用側。

### 設計上の条件

固定rig内の配置と移動中のrig姿勢を分ける。単眼には初期化・実寸スケールの条件が必要。画像処理はWebGPU、幾何推定・地図管理はWorkerとWASMを候補とし、GPU readbackを抑える。

### 段階導入・受け入れ基準

1. 既存実装の所在・APIと校正形式を確認し、関連GitHub Issueでスコープを確定する。
2. 互換性を保った最小経路を実装する。新経路のフィーチャーフラグは既定OFFとし、導入時に設定場所を定義する。
3. 校正済みステレオ入力で軌跡誤差・遅延・追跡喪失率を測り、追跡喪失時に無効な姿勢を正常値として出力しない。
4. 単体検証に加えて実カメラによる統合検証を記録する。

### ロールバック

抽出元の旧経路を移行中は保持し、フラグOFFで切り戻す。保存済み校正形式の互換読取りを保持する。初期雛形にはアルゴリズムもフラグもまだ存在しない。

### タスク管理

この文書はローカルの提案草案。実装着手前に本リポジトリのGitHub Issuesへ依存・DoD・チェックリスト・start/done/blockedログを記録する。Issueの作成・投稿は今回の初期配置には含まない。

## アーキテクチャ案

```mermaid
flowchart TD
    Camera["camera-source: 画像・内部校正"] --> Sync["time-space-sync: 時刻・配置"]
    Camera --> Tracking["visual-tracking: 姿勢・疎な地図"]
    Sync --> Tracking
    Tracking --> AR["AR: セッション・アンカー"]
    Tracking --> Reconstruction["photogrammetry: 深度・形状"]
    Camera --> Reconstruction
    Sync --> Reconstruction
    Camera --> Motion["realtime-motion-capture: 身体姿勢"]
    Sync --> Motion
    AR --> Rendering["aframe: 描画"]
    Reconstruction --> Rendering
    Motion --> Rendering
```

矢印は provider → consumer を表します。これは提案であり、雛形ではこれらの連携は実装していません。

## 要件と安全性

Node.js 24 以上と pnpm 11.28.8 が必要です。現在のサンプルはサンドボックス内で動作します。将来のカメラ・WebGPU 連携には、明示的に実装したサンドボックス外のランタイムと capability の確認が必要です。この雛形の一部として、公開済みパッケージやホスティングされたドキュメントは提供していません。

## 開発

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm run build
pnpm run typecheck
pnpm run lint
pnpm run test
pnpm run repo:check
```

パッケージ: `@kubohiroya/turbowarp-visual-tracking@0.6.0`（初期雛形。追跡アルゴリズムは未実装）。
バンドルは `dist/visual-tracking.js`、契約は `dist/extension-manifest.json` です。

`pnpm run check` は、生成物が Git と一致するかも検査します。最初のファイルをコミットしたあとで実行してください。雛形の生成では、最初のコミットもリモートへの公開も行いません。

## ブロック一覧

ブロック一覧は `src/block-definitions.json` から生成され、[README.md](README.md#block-reference) に載っています。

## ライセンス

MPL-2.0。
