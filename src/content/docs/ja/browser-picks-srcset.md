---
taskInputHash: 8c66d511ee91a0c1
title: ブラウザの選択方法
description: ブラウザが`srcset`属性に指定された画像の中から選択する方法
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: ja
---
ブラウザはどのようにして`srcset`属性に指定された画像の中から選択するのでしょうか？こちらは、幅と密度の指定に関する例と、デバイスとビューポートに基づいてブラウザがどのように判断するかのステップバイステップガイドです。

- HTMLの`srcset`属性を利用する際、ブラウザは提供されたソースのリストから最適な画像を選択するための一連のルールを使用します。これらのルールは、デバイスの表示特性（解像度、ピクセル密度）とビューポートのサイズに依存します。`srcset`属性は、幅（`w`ディスクリプターを使用）またはピクセル密度（`x`ディスクリプターを使用）に基づいて異なる画像を指定することを可能にします。それでは、各ケースを例とともに見ていきましょう。

1\. 幅ディスクリプター（`w`）:

以下の`srcset`属性があるとします。

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" alt="例の画像">

```

ブラウザは次のステップを踏みます：

a. デバイスのDPR（デバイスピクセル比）を決定します。たとえば、標準のディスプレイはDPRが1ですが、高解像度（Retina）ディスプレイは2以上のDPRを持ちます。

b. `srcset`内の各画像の実効幅を計算します。幅ディスクリプターをDPRと掛けます。DPRが1のデバイスの場合：

- example-small.jpg: 400 \* 1 = 400px

- example-medium.jpg: 800 \* 1 = 800px

- example-large.jpg: 1600 \* 1 = 1600px

c. 実効幅をビューポート幅と比較します。ビューポート幅が420pxであるとすると、ブラウザはビューポート幅に等しいかそれ以上の実効幅を持つ最小の画像を選択します。この場合、`example-medium.jpg`を選択します。

1\. ピクセル密度ディスクリプター（`x`）:

以下の`srcset`属性があるとします。

```html

<img src="example-1x.jpg" srcset="example-1x.jpg 1x, example-2x.jpg 2x, example-3x.jpg 3x" alt="例の画像">

```

ブラウザは次のステップを踏みます：

a. デバイスのDPR（デバイスピクセル比）を決定します。たとえば、標準のディスプレイはDPRが1ですが、高解像度（Retina）ディスプレイは2以上のDPRを持ちます。

b. デバイスのDPRを`srcset`内の`x`ディスクリプターと比較します。この場合、以下のディスクリプターを持つ3つの画像があります：

- example-1x.jpg: 1x

- example-2x.jpg: 2x

- example-3x.jpg: 3x

c. デバイスのDPRに最も近い`x`ディスクリプターを持つ画像を選択します。DPRが1のデバイスでは、ブラウザは`example-1x.jpg`を選択し、DPRが2のデバイスでは`example-2x.jpg`を選択します。

また、幅ディスクリプター（`w`）を使用する際に、さまざまなビューポート幅で画像がどのように表示されるかについての情報を提供するために、`sizes`属性を`srcset`属性と組み合わせて使用することも重要です。こちらがその例です：

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" sizes="(max-width: 480px) 100vw, (max-width: 960px) 50vw,

```
