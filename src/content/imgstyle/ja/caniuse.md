---
taskInputHash: 35d77d4b36114926
title: キーブラウザ機能
description: 画像関連のHTMLとCSS機能のブラウザ互換性に関する総合的なリファレンス
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: ja
---
## コアレスポンシブイメージ機能

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`<picture>` 要素](https://caniuse.com/picture) | 97.29% | メディアクエリを含む複数の画像ソース用コンテナ |
| [`<img>` `srcset` と `sizes` 属性](https://caniuse.com/srcset) | 97.29% | 幅/密度記述子を使用したレスポンシブイメージ |
| [CSS イメージ `image-set()`](https://caniuse.com/css-image-set) | 90.22%-97.09% | CSSでのレスポンシブ背景イメージ |
| [WebP 形式](https://caniuse.com/webp) | 96.82% | 優れた圧縮を持つモダンイメージ形式 |
| [AVIF 形式](https://caniuse.com/avif) | 94.59% | 優れた圧縮を持つ次世代イメージ形式 |
| [JPEG XL 形式](https://caniuse.com/jpegxl) | 14.07% | 非常に優れた形式、GoogleがChromeに追加すれば96%に達する可能性 |
| [基本的な SVG](https://caniuse.com/svg) | 97.78% | ベクターグラフィックスのサポート |

## ローディング & パフォーマンス

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`loading="lazy"`](https://caniuse.com/loading-lazy-attr) | 96.01% | ネイティブのイメージ遅延読み込み |
| [`fetchpriority`](https://caniuse.com/mdn-html_elements_img_fetchpriority) | 91.15% | リソース読み込み優先度の制御 |
| [`decoding="async"`](https://caniuse.com/mdn-html_elements_img_decoding) | 95.56% | 非同期画像デコード |
| [`content-visibility: auto`](https://caniuse.com/css-content-visibility) | 89.42% | 画面外の画像のレンダリングをスキップ |

## CSS イメージ機能

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`object-fit`](https://caniuse.com/object-fit) | 97.29% | 画像がコンテナをどのように埋めるかを制御 |
| [`object-position`](https://caniuse.com/object-position) | 97.29% | コンテナ内の画像位置を制御 |
| [`aspect-ratio`](https://caniuse.com/mdn-css_properties_aspect-ratio) | 94.78% | 画像コンテナのアスペクト比を設定 |
| [`image-orientation`](https://caniuse.com/css-image-orientation) | 96.58% | EXIF の向きを尊重 |
| [`image-orientation: from-image`](https://caniuse.com/mdn-css_properties_image-orientation_from-image) | 95.35% | 自動EXIF向き |

## CSS 背景画像機能

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`background-size: `](https://caniuse.com/css-background-size) | 96.68% | 背景画像のサイズをバックグラウンド起点に対して調整 |
| [`background-origin`](https://caniuse.com/mdn-css_properties_background-origin) | 96.68% | 背景サイズ、切り取りなどが何に対して相対的かを設定 |
| [`background images`](https://caniuse.com/mdn-css_properties_background-image_multiple_backgrounds) | 96.68% | 複数の背景画像 |
| [`background-blend-mode`](https://caniuse.com/css-backgroundblendmode) | 97.14% | 複数の背景をブレンド |

## イメージレンダリング

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`image-rendering: auto`](https://caniuse.com/css-image-rendering) | 96.15% | 画像スケーリング品質の制御 |
| [`image-rendering: pixelated`](https://caniuse.com/mdn-css_properties_image-rendering_pixelated) | 96% | ピクセレートレンダリングをヒント |
| [`image-rendering: crisp-edges`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 19.98%	+ 76.17% = 96.15% | シャープなレンダリングをヒント |
| [`image-rendering: -webkit-optimize-contrast`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 76.17% + 19.98% = 96.15% | （別名）シャープなレンダリングをヒント |
| [`image-rendering: smooth`](https://caniuse.com/mdn-css_properties_image-rendering_smooth) | 2.36% | |

## ブレンドモード & 合成

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`mix-blend-mode`](https://caniuse.com/css-mix-blend-mode) | 79.58-97.1% | 下の要素とブレンド |
| [`background-blend-mode`](https://caniuse.com/css-background-blend-mode) | 97.14% | 複数の背景をブレンド |
| [`isolation`](https://caniuse.com/css-isolation) | 96.11% | ブレンドコンテキストの制御 |

## 画像ボーダー & エフェクト

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`border-radius`](https://caniuse.com/border-radius) | 97.74% | 画像の角を丸める |
| [`box-shadow`](https://caniuse.com/css-boxshadow) | 97.74% | ドロップシャドウと光沢エフェクト |
| [`backdrop-filter`](https://caniuse.com/css-backdrop-filter) | 90.07-96.72% | 要素の背後のぼかし/エフェクト |
| [`mask-image`](https://caniuse.com/css-masks) | 92.47-97.33% | 複雑な形状のマスキング |
| [`clip-path`](https://caniuse.com/css-clip-path) | 96.69% | 形状/パスに切り取る |
| [`filter`](https://caniuse.com/css-filters) | 97.16% | ビジュアルフィルタ (ぼかし、明るさ、コントラスト、ドロップシャドウ、グレースケール、色相回転、反転、不透明度、セピア、飽和) |
| [`will-change`](https://caniuse.com/will-change) | 97.17% | 稀に使用され、主にアニメーションの最適化に役立つ |

## SVG 機能

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [基本的な SVG](https://caniuse.com/svg) | 97.78% | ベクターグラフィックスのサポート |
| [SVG フィルタ](https://caniuse.com/svg-filters) | 97.74% | 高度なビジュアルエフェクト |
| [SVG を `<img>` で使用](https://caniuse.com/svg-img) | 97.78% | SVG 画像ソースとして使用 |
| [SVG ファビコン](https://caniuse.com/link-icon-svg) | 77.63% | ベクターファビコン |
| [`<use>` 要素](https://caniuse.com/mdn-svg_elements_use) | 96.65% | SVG 要素の再利用 |
| [SVG マスク](https://caniuse.com/svg-masks) | 96.21% | 複雑なマスキングエフェクト |
| [SVG を CSS の背景として](https://caniuse.com/svg-css) | 97.78% | ベクターバックグラウンド |

## CSS グラデーション

| 機能 | サポート | 説明 |
|---------|---------|-------------|
| [`linear-gradient()`](https://caniuse.com/css-gradients) | 97.67% | 線形カラー遷移 |
| [`radial-gradient()`](https://caniuse.com/css-gradients) | 97.67% | 放射状カラー遷移 |
| [`conic-gradient()`](https://caniuse.com/css-conic-gradients) | 96.67% | 円形カラー遷移 |
| [`mask-image: linear-gradient()`](https://caniuse.com/css-masks) | 96.3% | グラデーション不透明マスク |

注：ブラウザサポートの割合は、2025年2月時点でのcaniuse.comのデータであり、グローバル使用統計を示しています。サポートが95%以上の機能は、一般的にはプロダクション環境でフォールバックなしで使用できます。サポートが90%以上の機能は、オーディエンスに応じてフォールバックが必要な場合があります。サポートが90%未満の機能は、使用に注意が必要であり、適切なフォールバックが必要です。

## 関連リンク

- [caniuse.com](https://caniuse.com/)
- [caniuse.com のすべての機能](https://caniuse.com/ciu/index)
- [MDN Web Docs - HTML での画像](https://developer.mozilla.org/ja/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [MDN Web Docs - レスポンシブイメージ](https://developer.mozilla.org/ja/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Google Web Fundamentals - 画像](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/image-optimization)
