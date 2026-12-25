# Idios

日常的に発生するデータ処理を片付けるツール・ソフトウェアを作っている。
配布しやすくすぐ使えるパッケージングを心がけている。

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white">
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white">
</p>

```text
local-first tools / media workflow / practical packaging
```

![活動状況](assets/activity.svg)

## 現在のフォーカス

**ALLAGAN EYE v0.4.0** のリリース準備中（KO / ASSIST 検出 → スコア順ハイライト → クリップ切り抜き）。最新リリースは v0.3.2 です。

## 作っているもの

### ALLAGAN EYE — FF14 フロントライン録画の整理ツール
- 2〜4 時間の録画から試合の切れ目を自動検知し、無劣化 MP4 に分割
- v0.4.0 では KO / ASSIST インジケータ検出 → スコア順ハイライト → クリップ切り抜きを開発中
- Windows 向け GUI（Tauri）+ CLI、Python / FFmpeg 同梱の Portable ZIP

[公開ページ](https://idios.github.io/kobutachan-allaganeye) ·
[GitHub](https://github.com/Idios/kobutachan-allaganeye) ·
[最新リリース](https://github.com/Idios/kobutachan-allaganeye/releases/latest)

### FF14 フロントライン早見表
- フロントラインのルール・ジョブ補正・出典を 1 画面にまとめた非公式早見表
- 日本語・英語・ドイツ語・フランス語・韓国語・簡体字・繁体字に対応

[早見表を開く](https://idios.github.io/kobutachan-ffxiv-research/frontline/)

### FL統計
- フロントラインの戦績統計サイト

[FL統計を開く](https://ff14-fl-stats-web.idios.workers.dev)

### FFXIV リサーチ
- FFXIV の事業・人口の 3 年予測などの調査レポート
- 調査・検証用のエージェントスキル（`.agents/skills/`）を整備

[GitHub](https://github.com/Idios/kobutachan-ffxiv-research)

## 活動状況

<!-- ACTIVITY:START -->
- 公開中の表示対象リポジトリ: **5**
- 主な言語: **Python、HTML**
- 最終更新: 2026-12-25 23:56 UTC

| リポジトリ | 内容 | 最終更新 |
| --- | --- | --- |
| [kobutachan-allaganeye](https://github.com/Idios/kobutachan-allaganeye) | FF14 フロントラインの長時間録画動画を、試合ごとに自動分割するツール。 | 2026-12-25 |
| [allaganeye-tracker](https://github.com/Idios/allaganeye-tracker) | FF14 フロントライン リザルト画面スクショOCR 個人戦績＆報酬トラッカー | 2026-12-25 |
| [allaganeye-stats](https://github.com/Idios/allaganeye-stats) | FF14フロントラインの戦績をOCR読み取りするツール | 2026-12-24 |
| [ff14-fl-reference](https://github.com/Idios/ff14-fl-reference) | ff14 Frontline References | 2026-12-22 |
| [kobutachan-ffxiv-research](https://github.com/Idios/kobutachan-ffxiv-research) | FFXIVに関する各種調査レポートおよびその調査スキル・ツール | 2026-12-21 |
<!-- ACTIVITY:END -->
