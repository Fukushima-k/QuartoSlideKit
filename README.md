# QuartoSlideKit

心理学実験「間接質問法」の既存 CSS と SCSS を出発点とした、
学会発表・講義・研究会向けの Quarto Reveal.js 拡張機能です。

## 導入

新規発表を作る場所で：

```sh
quarto use template Fukushima-k/QuartoSlideKit
```

既存プロジェクトには：

```sh
quarto add Fukushima-k/QuartoSlideKit
```

既存 QMD の YAML で従来の `theme` や `css: styles.css` を外し、
`format: slidekit-revealjs` を指定する。旧 CSS との完全互換は保証しない。
更新前に Git で変更を保存し、旧資料は必要に応じて拡張のバージョンを固定する。

オフラインでの導入では、`_extensions/slidekit/` を
使用先の Quarto プロジェクトの `_extensions/` にコピーしてください。

## 使用方法

```yaml
---
title: "研究発表"
format: slidekit-revealjs
lang: ja-JP
---
```

```sh
quarto preview template.qmd
quarto render template.qmd
```

Quarto が PATH にない Mac でも、RStudio に付属する Quarto を直接実行できます：
```sh
/Applications/RStudio.app/Contents/Resources/app/quarto/bin/quarto render template.qmd
```

## クラス一覧

| 目的 | クラス |
| --- | --- |
| 文字サイズ | compact, small, tiny, large, lead |
| 色・配置 | accent, muted, text-left, text-center, text-right, no-emphasis, no-wrap |
| 下線マーカー | marker, marker-yellow, marker-blue, marker-pink, marker-green |
| 基本ボックス | box-basic, box-important, box-note, box-big |
| 学術ボックス | sk-definition, sk-theorem, sk-proof, sk-example, sk-takeaway, sk-box-label |
| レイアウト | columns・column（Quarto標準）、sk-grid と two / three / wide-left / wide-right |
| 余白 | spacer-s, spacer-m, spacer-l |
| 図表 | sk-table-striped, check-table, sk-figure, caption, inline-icon |
| 数式・出典 | sk-math, sk-math-compact, sk-references, footer-note |
| 操作要素 | sk-interactive |
| スライド全体 | sk-minimal, sk-section, sk-full |

```markdown
## 定義

::: {.sk-definition}
[定義]{.sk-box-label}

確率変数の期待値を $E[X]$ とする。
:::
```

## 下線マーカー（v0.1.1）

文字の下側を蛍光ペンで引いたように強調します。従来の `**強調**` は変わりません。

```markdown
[重要な概念]{.marker}
[比較対象]{.marker-blue}
[注意点]{.marker-pink}
[結果]{.marker-green}
[**太字とマーカー**]{.marker}
```

`.marker` と `.marker-yellow` は同じ黄色です。白などの明るい背景での使用を想定しています。
マーカーの中で太字を使うと、テキスト色を変えずに太字になります。

色と太さ（開始位置の割合）を `custom.css` で変更できます。

```css
.reveal {
  --sk-marker-yellow: #ffe28a;
  --sk-marker-start: 60%;
}
```

## 個別の配色調整

プロジェクトごとに `custom.css` を作成し、YAML で追加します。

```yaml
format:
  slidekit-revealjs:
    css: custom.css
```

```css
.reveal {
  --sk-accent: #164e63;
  --sk-emphasis: #a33b16;
}
```

## 機能の確認と開発

リポジトリのルートで `quarto render template.qmd` を実行する。
機能カタログは `quarto render showcase.qmd`。
インタラクティブ機能はブラウザで利用し、PDF では静止画になる。
研究データ収集用の実験は別途検証する。

現行 v0.1.1 は基本実装。用途別の独立テーマ、PDF の完全な最適化、
外部実験の共通ライブラリ化は今後の拡張対象。
研究データ・質問項目・既存授業資料は含まない。

### 更新

```sh
quarto update extension Fukushima-k/QuartoSlideKit
```

ローカル ZIP からも `quarto add /path/to/QuartoSlideKit.zip` で導入できます。
