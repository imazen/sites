---
taskInputHash: 12da9c68716c912f
title: '`<picture>`要素の使用例'
description: レスポンシブ画像、アートディレクション、異なる画像フォーマットのための`<picture>`要素の使用例を紹介します。
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: ja
---
以下は`<picture>`要素の使用例とその説明です：

1\. レスポンシブ画像の例：

```html
<picture>
  <source srcset="image-large.jpg" media="(min-width: 768px)" />
  <source srcset="image-medium.jpg" media="(min-width: 480px)" />
  <img src="image-small.jpg" alt="An image" />
</picture>
```

説明: この例では、`<picture>`要素を使用して異なる画面サイズに対する異なる画像ソースを提供しています。`<source>`要素は "srcset"属性と"media"属性を使用して、各ソースが使用される条件を指定しています。`<img>`要素は、古いブラウザや`<source>`要素で指定された条件が満たされない場合のフォールバックとして使用されます。

2\. アートディレクションの例：

```html
<picture>
  <source srcset="image-wide.jpg" media="(orientation: landscape)" />

  <img src="image-portrait.jpg" alt="An image" />
</picture>
```

説明: この例では、`<picture>`要素を使用してデバイスの向きに応じた異なる画像ソースを提供しています。`media`属性に"(orientation: landscape)"を設定した`<source>`要素は、ワイドスクリーン用の画像ソースを指定し、`<img>`要素がポートレートスクリーン用の画像ソースを指定しています。

3\. 異なる画像フォーマットの例：

```html
<picture>
  <source srcset="image.webp" type="image/webp" />

  <source srcset="image.png" type="image/png" />

  <img src="image.jpg" alt="An image" />
</picture>
```

説明: この例では、`<picture>`要素を使用して異なる画像フォーマットに対する異なる画像ソースを提供しています。`<source>`要素は、"srcset"属性と"type"属性を使用して画像フォーマットを指定しています。`<img>`要素は、`<picture>`要素をサポートしない古いブラウザ用のフォールバックとして機能します。

## ブレークポイント

レスポンシブデザインにおいて、ブレークポイントは、ビューポートのサイズに基づいてウェブサイトやアプリケーションのレイアウトを変更する際に使用されます。ブレークポイントは通常、CSSのメディアクエリを使用して定義され、画面の幅に応じて異なるスタイルが適用されます。これらのブレークポイントは`<picture>`要素と連携して、異なる画面サイズに合わせた異なる画像ソースを提供することができます。

例えば、上記の一つ目の例では、`media`属性を使用して、どのスクリーン幅でどのソースが使用されるべきかを指定しました。スクリーン幅が768ピクセル以上の場合、`image-large.jpg`ソースが使用されます。幅が480ピクセル以上768ピクセル未満の場合、`image-medium.jpg`ソースが使用されます。そして、幅が480ピクセル未満の場合、`image-small.jpg`ソースが使用されます。これにより、デバイスに適したサイズの画像を提供し、ページロード時間の短縮とユーザーエクスペリエンスの向上を実現できます。

ブレークポイントは任意のスクリーンサイズで定義でき、複数のブレークポイントを使用して、多様なデバイスに対応したレイアウトを作成することができます。ブレークポイントと`<picture>`要素を組み合わせることにより、どのデバイスでも美しく見える柔軟でレスポンシブなデザインを作成できます。
